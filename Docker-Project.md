# Objective
The objective of our lab this time is to configure docker and docker-compose to build a project of our choosing. Following the constraints of it being not a wiki, having multiple components such as web and database containers, and we must have to customize the docker compose file. 

## PostgreSQL
The first thing that we will need to install is PostgreSQL. We need PostgreSQL is that is the database that Metabase runs the best on and is recommended to use. MariaDB and MySQL can also be used but using those databases will require extra steps to switch it to one of those databases. PostgreSQL can be installed using the following command:

`sudo apt install postgresql`

After installing postgresql the postgresql.conf file needs to be edited to allow connections to the PostgreSQL server from other ips and not just the local host. As in this case our local host is an Ubuntu server, so we will need to access it from a different vm like wks01. The command to change the .conf file is:

`nano /etc/postgresql/*/main/postgresql.conf`

In the .conf file the line "_#listen_addresses = 'localhost'_" needs to be changed to:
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


## Docker-compose.yml File
Once the database has been set up it is now time to edit the docker-compose.yml file so it is sutible for running Metabase with a PostgreSQL database named metabaseappdb. The docker-compose.yml file can be found [here](https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker). This is from Metabase's own set-up procedure page. When creating the docker-compose.yml file there are some things that need to be changed to make it work. 

For any of the parts asking about the data base user and password you must set it to the user and password you created for the PostgreSQL database. The specific ones that need to be changed are:

`MB_DB_USER: (enter your user here)` 

`MB_DB_PASS: (enter your password here)`

`POSTGRES_USER: (enter your user here)`

`POSTGRES_PASSWORD: (enter your password here)`

## Final Steps
Now that the docker-compose.yml file has been created it can be started and the container created. To do this use the command:

`docker compose up -d`

That command will use the docker-compose.yml file to create a container. As specified in the file the container will be made under the name metabase. To see if the command successfully created the container and turned the container on, use the command:

`docker ps`

That will tell you the active containers and the ports that they are running on. If everything has been properly configured there should be two containers running. The metabase container should say 0.0.0.0:3000/tcp, and the second container should be named docker.entrypoint
and should be running on port 5432/tcp. This second container specifies what port the metabase container will use to connect/communicate with the PostgreSQL database metabaseappdb. 

If the metabase container is up and running, you must now navigate to wks01. On wks01 the first thing that must be done is to change the inbound firewall rules to allow for connections on port 3000. This can be done by going to Windows Defender Firewall, selecting Advanced, and then finding where Inbound rules are on the left hand side of the screen. Once in the Inbound Rules, select to create a new rule.