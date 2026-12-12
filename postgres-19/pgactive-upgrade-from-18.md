# Upgrading a pgactive Group From postgres-18

Switching the image from `postgres-18` to `postgres-19` on an existing data
directory does not work: the entrypoint skips `initdb` when `PG_VERSION`
exists, and PostgreSQL 19 refuses to start on an 18 data directory.

`pg_upgrade` is not an option either. pgactive identifies a node by
`(sysid, timeline, dboid)`, and `pg_upgrade` creates a new cluster with a new
system identifier, so the upgraded node no longer matches its slots and
`pgactive_nodes` entry.

Upgrade node by node instead:

1. On a node that stays in the group, detach the node to upgrade:
   `SELECT pgactive.pgactive_detach_nodes(ARRAY['<node_name>']);`
2. Stop its container, move the data directory aside, switch the image to
   `postgres-19` and start it on an empty directory (fresh `initdb`).
3. Recreate the foreign servers and user mappings, then
   `pgactive.pgactive_join_group(...)` using a remaining 18 node as
   `join_using_dsn`. The join runs `pg_dump`/`pg_restore` from the joining
   node's own binaries (19), which can dump an 18 server.
4. Repeat for the remaining nodes.

While both versions are in the group, pgactive disables the send/recv
protocol between nodes of different major versions and keeps the binary
protocol (`src/pgactive_output.c`). The test below checks that this works;
keep the mixed-version window short anyway.

Every 18 node must accept `pgactive` as an output plugin. Images built before
`output_plugin_libraries` was added to the `postgres-18` config (PostgreSQL
18.7+) fail the join with `library "pgactive" may not be used as an output
plugin`. PostgreSQL 18.0–18.6 have no such restriction.

## Mixed-Version Test

Join a 19 node to an 18 seed, then replicate DML and DDL in both directions.

```sh
export PG18_IMAGE="${PG18_IMAGE:-ghcr.io/aca/containers/postgres-18:latest-amd64}"
export PG19_IMAGE="${PG19_IMAGE:-ghcr.io/aca/containers/postgres-19:latest-amd64}"

docker rm -f pgmix-18 pgmix-19 >/dev/null 2>&1 || true
docker network rm pgmix-net >/dev/null 2>&1 || true
docker network create pgmix-net

docker run -d --name pgmix-18 --network pgmix-net "$PG18_IMAGE"
docker run -d --name pgmix-19 --network pgmix-net "$PG19_IMAGE"

for name in pgmix-18 pgmix-19; do
  for i in $(seq 1 60); do
    docker exec "$name" pg_isready -U postgres >/dev/null 2>&1 && break
    sleep 1
  done
  docker exec "$name" pg_isready -U postgres
done
```

If the 18 image does not set `output_plugin_libraries` yet:

```sh
docker exec pgmix-18 psql -U postgres \
  -c "ALTER SYSTEM SET output_plugin_libraries = pgoutput, test_decoding, pgactive;" \
  -c "SELECT pg_reload_conf();"
```

Leave the list unquoted: `ALTER SYSTEM SET ... = 'a, b'` stores a single
element.

### Create The Group On 18

```sh
docker exec -i pgmix-18 psql -v ON_ERROR_STOP=1 -U postgres -d postgres <<'SQL'
CREATE EXTENSION IF NOT EXISTS pgactive;
CREATE SERVER s18 FOREIGN DATA WRAPPER pgactive_fdw OPTIONS (host 'pgmix-18', port '5432', dbname 'postgres');
CREATE USER MAPPING FOR postgres SERVER s18 OPTIONS (user 'postgres');
CREATE SERVER s19 FOREIGN DATA WRAPPER pgactive_fdw OPTIONS (host 'pgmix-19', port '5432', dbname 'postgres');
CREATE USER MAPPING FOR postgres SERVER s19 OPTIONS (user 'postgres');

CREATE TABLE public.t (id text PRIMARY KEY, n numeric, ts timestamptz, j jsonb, a int[], u uuid, b bytea, r tstzrange);
INSERT INTO public.t VALUES ('18-pre', 1.5, '2026-01-01 00:00+00', '{"k":1}', '{1,2}', gen_random_uuid(), '\xdead', '[2026-01-01,2026-02-01)');

SELECT pgactive.pgactive_create_group(
  node_name := 'n18',
  node_dsn := 'user_mapping=postgres pgactive_foreign_server=s18'
);
SELECT pgactive.pgactive_wait_for_node_ready();
SQL
```

### Join From 19

```sh
docker exec -i pgmix-19 psql -v ON_ERROR_STOP=1 -U postgres -d postgres <<'SQL'
CREATE EXTENSION IF NOT EXISTS pgactive;
CREATE SERVER s18 FOREIGN DATA WRAPPER pgactive_fdw OPTIONS (host 'pgmix-18', port '5432', dbname 'postgres');
CREATE USER MAPPING FOR postgres SERVER s18 OPTIONS (user 'postgres');
CREATE SERVER s19 FOREIGN DATA WRAPPER pgactive_fdw OPTIONS (host 'pgmix-19', port '5432', dbname 'postgres');
CREATE USER MAPPING FOR postgres SERVER s19 OPTIONS (user 'postgres');

SELECT pgactive.pgactive_join_group(
  node_name := 'n19',
  node_dsn := 'user_mapping=postgres pgactive_foreign_server=s19',
  join_using_dsn := 'user_mapping=postgres pgactive_foreign_server=s18'
);
SELECT pgactive.pgactive_wait_for_node_ready();
SELECT node_name, node_status FROM pgactive.pgactive_nodes ORDER BY node_name;
SQL
```

Expected status:

```text
n18 | r
n19 | r
```

If the join hangs, check `docker logs pgmix-19`. A failed join leaves the node
in state `i` and needs a fresh container to retry.

### Replicate Both Ways

```sh
docker exec pgmix-18 psql -v ON_ERROR_STOP=1 -U postgres -d postgres \
  -c "INSERT INTO public.t VALUES ('18-live', 2.5, '2026-03-01 00:00+00', '{\"k\":[1,2]}', '{3}', gen_random_uuid(), '\xbeef', '[2026-03-01,)');" \
  -c "CREATE TABLE public.ddl18 (id int PRIMARY KEY);" \
  -c "SELECT pgactive.pgactive_wait_for_slots_confirmed_flush_lsn(NULL, NULL);"

docker exec pgmix-19 psql -v ON_ERROR_STOP=1 -U postgres -d postgres \
  -c "INSERT INTO public.t VALUES ('19-live', 3.5, '2026-04-01 00:00+00', '{\"k\":null}', '{}', gen_random_uuid(), '\x00', 'empty');" \
  -c "UPDATE public.t SET n = n + 10 WHERE id = '18-pre';" \
  -c "CREATE TABLE public.ddl19 (id int PRIMARY KEY);" \
  -c "SELECT pgactive.pgactive_wait_for_slots_confirmed_flush_lsn(NULL, NULL);"

for name in pgmix-18 pgmix-19; do
  docker exec "$name" psql -U postgres -d postgres -Atc \
    "SELECT md5(string_agg(t::text, '|' ORDER BY id)), to_regclass('public.ddl18') IS NOT NULL, to_regclass('public.ddl19') IS NOT NULL FROM public.t;"
done
```

Both nodes should print the same hash followed by `|t|t`.

## Cleanup

```sh
docker rm -f pgmix-18 pgmix-19
docker network rm pgmix-net
```
