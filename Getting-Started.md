### Installation
* install [Node.js](https://nodejs.org/en/)
* clone: `https://github.com/LUCCA-Capstone/LUCCA.git`
***
### Getting dependencies
Open a console and run `npm install` inside the _root directory of lucca_ . This will download all dependencies being used by LUCCA. 
***
### Setting up Postgres database
Locate the `lucca.conf` and find the `[Database]` section, edit the following with the appropriate information for your `postgres` database setup.
```
user = <user>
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



 
