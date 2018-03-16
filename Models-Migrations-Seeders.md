The LUCCA software uses the promised-based ORM sequelize to create, populate, and interact with the postgres database of your choosing (Database setup/configuration can be found [here](https://github.com/LUCCA-Capstone/LUCCA/wiki/Getting-Started)).

Below you will find information on, and how to use, sequelize models, migrations, and seeders.
***
### Sequelize - [Models](http://docs.sequelizejs.com/manual/tutorial/models-definition.html)

***

A single sequelize model, in the most basic of terms, is the schema definition for a single table in the database, with the exception of the index.js model which is used to create the connection needed between the LUCCA software and the database itself.

The best way to create a new model is to run the command: 

* `sequelize model:generate --name (name of table) --attributes "(attribute name):(attribute value), (attribute name):(attribute value),...`
   * example: `LUCCA>sequelize model:generate --name person --attributes "first:string, last:string`

After running this command two new files will be created.  The first is the new model and the second is a migration file (We'll get to these later).  Below is an example of the newly created person model:

```
'use strict';
module.exports = (sequelize, DataTypes) => {
  var person = sequelize.define('person', {
    first: DataTypes.STRING,
    last: DataTypes.STRING
  }, {
    classMethods: {
      associate: function(models) {
        // associations can be defined here
      }
    }
  });
  return person;
};
```

As you can see our new model is defined as _person_ and that there are two attributes: _first_ and _last_, that are of data type string.  You can also see that by default the model has no associations with any other model, you will need to manually update this case-by-case for each models [associations](http://docs.sequelizejs.com/manual/tutorial/associations.html).

If you need to further define an attribute in your model you will need to place all defining attributes within curly brackets after the attribute definition.  For example, lets say we wanted to ensure that the _first_ attribute of our _person_ model could not be a null value and that, unless specified, had a default value of "Bob".  Then we would do something like this:
```
first:
    {
      type: DataTypes.STRING,
      allowNull: false,
      defaultValue: 'Bob'
    },
last: DataTypes.STRING
```

**Further defining an attribute can be useful for:**
* Defining a primary key.
* Defining a default value for an attribute.
* Defining any restriction on the attribute.

**Note: While not necessary, you can make the models more user friendly by changing the code from this:**
```
'use strict';
module.exports = (sequelize, DataTypes) => {
  var person = sequelize.define('person', {
    first: DataTypes.STRING,
    last: DataTypes.STRING
  }, {
    classMethods: {
      associate: function(models) {
        // associations can be defined here
      }
    }
  });
  return person;
};
```
to
```
'use strict';
module.exports = (sequelize, DataTypes) => {
  var person = sequelize.define('person', {
    first: DataTypes.STRING,
    last: DataTypes.STRING
  };

  person.associate = (models) => {
    // associations can be defined here
  };

  return person;
};
```
the `person.associate` can be a more descriptive way of defining your models associations with other models then the one used in the default creation.  Both work the same.

***
### Sequelize - [Migrations](http://docs.sequelizejs.com/manual/tutorial/migrations.html)

***

Whenever you run the sequelize command to auto-generate a new model sequelize will automatically create a matching migration file.  These files are then used to auto-generate the database schema using a single sequelize command.

**About Migration Files:**
* sequelize will automatically create an _id_ attribute and set it as the primary key of the table.
* sequelize will automatically create a _createdAt_ attribute and set its data type to be of type Date.
* sequelize will automatically create an _updatedAt_ attribute and set its data type to be of type Date.
* migration files need to be 1:1 with their model counterparts.
* You will need to manually remove/edit any automatically created attributes if your desired database table differs from the pre-generated migration.
   * `timestamps:false` will need to be specified in both the migration and model files if you do not desire to use the createdAt and/or updatedAt fields.

When you have confirmed that both your migration files and model files are 1:1, and you've properly [configured](https://github.com/LUCCA-Capstone/LUCCA/wiki/Getting-Started) the database settings, you can run the command:

* sequelize db:migrate

This command will populate your database with all pre-defined table descriptions as describe in your migration files.

### Note - If you've run this command before and get a message claiming everything is up-to-date you can run the command:

* sequelize db:migrate:undo:all

to reset the migration.

***
### Sequelize - [Seeders](http://docs.sequelizejs.com/manual/tutorial/migrations.html)

***

Seeder files are useful for quickly populating data into the database.  To quickly create a seeder file you can run the command:

* `sequelize seed:generate --name (seed file name)`
   * example: `LUCCA>sequelize seed:generate --name add-person` 

This command will populate a file that looks like this:
```
'use strict';

module.exports = {
  up: (queryInterface, Sequelize) => {
    /*
      Add altering commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.bulkInsert('Person', [{
        name: 'John Doe',
        isBetaMember: false
      }], {});
    */
  },

  down: (queryInterface, Sequelize) => {
    /*
      Add reverting commands here.
      Return a promise to correctly handle asynchronicity.

      Example:
      return queryInterface.bulkDelete('Person', null, {});
    */
  }
};
```  
Following the example in the commented code you can quickly insert, update, or remove data to, or from, the database using sequelize bulkCreate, bulkUpdate, or bulkDelete commands. You can find additional examples on using these commands [here](http://docs.sequelizejs.com/manual/tutorial/instances.html).

***
Sequelize - .sequelizerc file

***
Any time you run any of the sequelize commands described above this .sequelizerc file is referenced.  It tells sequelize where the database configurations can be found as well as where to find/store any of the model, migration, or seeder files.