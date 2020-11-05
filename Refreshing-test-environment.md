## Refreshing test db

1) Get DB dump from production
2) Search and replace the production user with the test user in the sql file

Using, for example on macOS

```sed -i '' -e 's/energysparksproductiondbuser/energysparkstestdbuser/' energysparksproductiondb.20201105.sql```

3) On test, drop all tables, schema

```
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;

You may also need to restore the default grants.

GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```

4) Run psql against test database and import database

```
psql -h <hostname> -U <db-user>  <db-name> <  file-name.sql
```

5) Nobble email users on test
```
bin/run_as_webapp bundle exec rake utility:prepare_test_server
```
6) Reset active storage buckets on test and copy production bucket contents
```
bin/run_as_webapp bundle exec rake utility:clear_active_storage_bucket
bin/run_as_webapp bundle exec rake utility:copy_active_storage_bucket[*INSERT PRODUCTION ACTIVE STORAGE BUCKET-NAME*]
```