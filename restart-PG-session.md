Stopping pg session

```
pg_ctl -D /usr/local/var/postgres stop -s -m fast
```

After the session has been killed to forget to restart. 

```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start