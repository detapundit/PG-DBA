mkdir -p /backups/pg_lab

Scenario A: Full Single-Database Backup & Restore (Custom Format)

pg_dump -U postgres -h localhost -Fc -v -d retail_ops \
  -f /backups/pg_lab/retail_ops_full.dump
  
  Restore into a fresh database:
  psql -U postgres -c "CREATE DATABASE retail_ops_restored;"
  
  Restore using pg_restore with 2 parallel jobs
pg_restore -U postgres -d retail_ops_restored -j 2 -v \
  /backups/pg_lab/retail_ops_full.dump
  
  pg_restore -U postgres -d postgres -C -c --if-exists -v \
  /backups/pg_lab/retail_ops_full.dump
  
Scenario B: Schema-Only vs. Data-Only Backup & Restore
Schema-only backup (DDL, no row data):

pg_dump -U postgres -d retail_ops -Fc --schema-only \
  -f /backups/pg_lab/retail_ops_schema.dump

Data-only backup (rows only, no CREATE TABLE):
pg_dump -U backup_admin -d retail_ops -Fc --data-only \
  -f /backups/pg_lab/retail_ops_data.dump

Restore data into existing tables:
pg_restore -U postgres -d retail_ops_restored --data-only --disable-triggers -v \
  /backups/pg_lab/retail_ops_data.dump
  (Using --disable-triggers during data-only restores avoids foreign-key/trigger ordering issues while loading rows.)


Scenario C: Specific Schema or Specific Table Backup & Restore
Backup only the sales schema:
pg_dump -U postgres -d retail_ops -Fc -n sales \
  -f /backups/pg_lab/sales_schema.dump
  
Backup only sales.orders and sales.customers:
pg_dump -U backup_admin -d retail_ops -Fc \
  -t sales.customers -t sales.orders \
  -f /backups/pg_lab/sales_core_tables.dump
  
Restore only sales.orders from a full retail_ops dump:

psql -U postgres -d retail_ops_restored -c "TRUNCATE TABLE sales.orders RESTART IDENTITY CASCADE;"

pg_restore -U postgres -d retail_ops_restored -t orders -n sales --data-only -v \
  /backups/pg_lab/retail_ops_full.dump
  
  
Scenario D: Backing Up and Restoring Roles & Globals Separately
Backup globals (roles, users, memberships, tablespaces) only:

pg_dumpall -U postgres --globals-only \
  -f /backups/pg_lab/cluster_globals.sql
  
  psql -U postgres -d postgres -f /backups/pg_lab/cluster_globals.sql
  
  Scenario E: Full Cluster Backup and Restore with pg_dumpall
  
  pg_dumpall -U postgres -v | gzip > /backups/pg_lab/full_cluster_$(date +%F).sql.gz
  
  gunzip -c /backups/pg_lab/full_cluster_2026-12-08.sql.gz | psql -U postgres -d postgres
  
  
  
  Scenario F: Restoring on Another Environment Without Matching Roles (--no-owner & --no-privileges)
  
  When moving a database to a local dev laptop or staging server where sales_app_user or dba_backup_role isn't configured, strip ownership and ACLs during restore so objects are owned by the restoring user.
  
  pg_restore -U postgres -d dev_sandbox --no-owner --no-privileges -v \
  /backups/pg_lab/retail_ops_full.dump
  
  
  Validation
  
  \c retail_ops_restored
\dn+                  -- List schemas and owners
\dt sales.* inventory.* audit.*  

SELECT count(*) AS customers FROM sales.customers;

SELECT count(*) AS orders FROM sales.orders;

SELECT count(*) AS products FROM inventory.products;

ANALYZE;              -- Refresh planner statistics after bulk restore
