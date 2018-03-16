### Installation
* install [Node.js](https://nodejs.org/en/)
* clone: `https://github.com/LUCCA-Capstone/LUCCA.git`
***
### Getting dependencies
Open a console and run `npm install` inside the _root directory of lucca_ . This will download all dependencies being used by LUCCA. 

**Note -** If you plan to use the predefined [Model](http://docs.sequelizejs.com/manual/tutorial/models-definition.html), [Migration](http://docs.sequelizejs.com/manual/tutorial/migrations.html), and/or [Seeder](http://docs.sequelizejs.com/manual/tutorial/migrations.html) files that are included with the LUCCA package, or you want to auto-generate your own files, you will need to also install [sequelize-cli](https://github.com/sequelize/cli) by running the additional command: `npm install -g sequelize-cli` inside the _root directory of lucca_.

###### Note - Refer to the [Models | Migrations | Seeders](https://github.com/LUCCA-Capstone/LUCCA/wiki/Models-Migrations-Seeders) page for sequelize-cli uses and examples after you have finished setting up your postgres database as described below.

***
### Setting up Postgres database
You will first need to choose where you want to have your postgres database hosted.  You have many [Premium ](https://www.postgresql.org/support/professional_hosting/northamerica/) options, and very few [Free](https://blog.dbi-services.com/a-free-postgresql-cloud-database/) options.  If you are using the LUCCA software in a university environment you should find out what database services your university offers, if any, and whether or not you can use them.    

Once you have decided where to host your postgres database you will need to locate the `lucca.conf` and find the `[Database]` section, edit the following with the appropriate information for your `postgres` database setup as defined by the configuration settings from the service of your choosing.
```
username = <username>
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

**Note -** If you plan to use the predefined [Model](http://docs.sequelizejs.com/manual/tutorial/models-definition.html), [Migration](http://docs.sequelizejs.com/manual/tutorial/migrations.html), and [Seeder](http://docs.sequelizejs.com/manual/tutorial/migrations.html) files that are included with the LUCCA package you will need to run these commands inside the _root directory of lucca_:

```
LUCCA>sequelize db:migrate
LUCCA>sequelize db:seed:all
LUCCA>npm start
``` 
If all commands above work then that means the [database] configurations were setup correctly and the LUCCA system is now online.  

<MORE NEEDS TO BE ADDED ABOUT RUNNING LUCCA>



 
