# Objective
The objective of our lab this time is to configure docker and docker-compose to build a project of our choosing. Following the constraints of it being not a wiki, having multiple components such as web and database containers, and we must have to customize the docker compose file. 

## PostgreSQL
The first thing that we will need to install is PostgreSQL. We need PostgreSQL is that is the database that Metabase runs the best on and is recommended to use. MariaDB and MySQL can also be used but using those databases will require extra steps to switch it to one of those databases. PostgreSQL can be installed using the following command:

`sudo apt install postgresql`

After installing postgresql the postgresql.conf file needs to be edited to allow connections to the PostgreSQL server from other ips and not just the local host. As in this case our local host is an Ubuntu server, so we will need to access it from a different vm like wks01. The command to change the .conf file is:

`nano /etc/postgresql/*/main/postgresql.conf`

In the .conf file the line "_#listen_addresses = 'localhost'_" need to be changed to:
_listen_addresses = '*'_

This will make the PostgreSQL server reachable from both IPv4 and IPv6. If you want it to be just IPv4 then it should be changed to _listen_addresses = '0.0.0.0'_. For just IPv6 it should be changed to _listen_addresses = '::'_.

Next the PostgresSQL needs to be started using the command: `systemctl start PostgreSQL`
To check if it has started properly run the command `systemctl status PostgreSQL`

## Creating a Database
To create a database using postreSQL you must first create a user and give it a password. This can be done by using the following sets of commands:
First use postgres(PostgreSQL's own user) to enter the sql: `sudo -u postgres psql`

In the sql create the user: `CREATE USER myuser WITH PASSWORD 'mypassword';` *Fill in my user with desired user and mypassword with the corresponding password. 

To give the user the ability to create databases: `ALTER USER myuser CREATEDB;`

To give them superuser privileges: `ALTER USER myuser WITH SUPERUSER;`

Now you can create a Postgres database for Metabase to use. The database can be created using the command:
`createdb metabaseappdb`

After creating a database for metabase, now you have run a Docker command that tells Metabase to use the created database. This can be done using the following command:

`docker run -d -p 8080:80 \`

  `-e "MB_DB_TYPE=postgres" \`

  `-e "MB_DB_DBNAME=metabaseappdb" \`

  `-e "MB_DB_PORT=5432" \`

  `-e "MB_DB_USER=name" \`

  `-e "MB_DB_PASS=password" \`

  `-e "MB_DB_HOST=my-database-host" \`

   `--name metabase metabase/metabase`


If the command runs successfully you should be given a long string of letters and numbers. That string is the container ID of the Metabase container.

## Docker-compose.yml File
Once the database has been set up and the docker container created it is now time to edit the docker-compose.yml file so it is sutible for running Metabase with a PostgreSQL database named metabaseappdb. The docker-compose.yml file can be found [here](https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker). This is from Metabase's own set-up procedure page. The docker-compose.yml file will look like this:

`version: "3.9"`

`services:`

  `metabase:`

    `image: metabase/metabase:latest`

    `container_name: metabase`

    `hostname: metabase`

    `volumes:`

      `- /dev/urandom:/dev/random:ro`
    `ports:`

      `- 3000:3000`

    `environment:`

      `MB_DB_TYPE: postgres`

      `MB_DB_DBNAME: metabaseappdb`

      `MB_DB_PORT: 5432`

      `MB_DB_USER: metabase`

      `MB_DB_PASS: mysecretpassword`

      `MB_DB_HOST: postgres`

    `networks:`

      `- metanet1`

    `healthcheck:`

      `test: curl --fail -I http://localhost:3000/api/health || exit 1`

      `interval: 15s`

      `timeout: 5s`

      `retries: 5`

  `postgres:`

    `image: postgres:latest`

    `container_name: postgres`

    `hostname: postgres`

    `environment:`

      `POSTGRES_USER: metabase`

      `POSTGRES_DB: metabaseappdb`

      `POSTGRES_PASSWORD: mysecretpassword`

    `networks:`

      `- metanet1`

`networks:`

  `metanet1:`

    `driver: bridge`






