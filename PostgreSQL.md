# admin tool
PG admin http://www.pgadmin.org/

# configuration
/etc/postgresql/.../postgresql.conf  
_listen_addresses_ add own address to be able to connect via PG admin  

# usage
CLI _psql_ (commands, not SQL, must be prefixed with \)  
\l lists databases  
\du lists roles  

## create user
_CREATE USER tester WITH PASSWORD 'test_password';_  
_GRANT ALL PRIVILEGES ON DATABASE "test_database" to tester;_

# raspberry tutorial
http://raspberrypg.org/2015/06/step-5-update-installing-postgresql-on-my-raspberry-pi-1-and-2/