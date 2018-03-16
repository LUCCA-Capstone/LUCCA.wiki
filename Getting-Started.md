### Installation
* install [Node.js](https://nodejs.org/en/)
* clone: `https://github.com/LUCCA-Capstone/LUCCA.git`
***
### Getting dependencies
Open a console and run `npm install` inside the _root directory of lucca_ . This will download most dependencies being used by LUCCA. 

If you plan to use the predefined [sequelize](http://docs.sequelizejs.com/): [Model](http://docs.sequelizejs.com/manual/tutorial/models-definition.html), [Migration](http://docs.sequelizejs.com/manual/tutorial/migrations.html), and/or [Seeder](http://docs.sequelizejs.com/manual/tutorial/migrations.html) files that are included with the LUCCA package, or you want to auto-generate your own files, you will need to also install [sequelize-cli](https://github.com/sequelize/cli) by running the command: `npm install -g sequelize-cli` inside the _root directory of lucca_.

###### Note - Refer to the [Models | Migrations | Seeders](https://github.com/LUCCA-Capstone/LUCCA/wiki/Models-Migrations-Seeders) page for sequelize-cli uses and examples.

***
### Setting up Postgres database
Locate the `lucca.conf` and find the `[Database]` section, edit the following with the appropriate information for your `postgres` database setup.
```
username = <user>
password = <password>
database = <database_test>
host = <host>
port = <port>
dialect = <postgres>
logging = <false>

remote_hostname= <remote_hostname>

remote_port= <remote_port>
```
***
### Starting LUCCA
Inside the root directory of LUCCA run the command `npm start`.

<MORE NEEDS TO BE ADDED ABOUT RUNNING LUCCA>



 
