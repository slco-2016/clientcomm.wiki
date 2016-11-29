# Getting developer environment running

## Migrations
To run migrations, you can run the following script to run to latest migration.
```javascript
var config = require('../knexfile');
var knex = require("knex")(config[env]);
knex.migrate.latest([config]); 
```

## Modifying knexfile.js connection settings
You will also need to configure the `knexfile.js` file. It is necessary to use the PostgreSQL as indicated in the example `development`, `testing`, and `production` objects. The reason for this is that ClientComm utilizes a number of raw SQL queries which include notation that is specific to PostgreSQL. In particular, it will be necessary to update the `connection.user` and `connection.database` values to whatever your configuration is.

## Setting development and production environment defaults
With those two files set up, you should be good to go. In order to set which environment you are working in, navigate to `app/db.js`. At the top of that file, the variable `env` should be set in the following manner: `var env = "development"`. You can update this variable to whatever object keys you have in you `knexfile.js`. This will allow you to control whether you are working in, for example, a testing environment, a development environment, or a production environment.

## External services
We do not automatically update Twilio's target endpoints for numbers for tests because their developer tools are really easy to use. Simply log in and repoint where a number goes to (to, for example, an [ngrok](https://ngrok.com/) tunnel URL. For Mailgun, we have a small helper file that will autoupdate Mailgun's endpoints via their API. This file is called `ngrokServer.js` and exists within the `devTools/` folder in the root directory of the repository.

## Styles
We use [Gulp](http://gulpjs.com/) for piping Sass into CSS for inclusion in the `public/` directory, included on pages. Make sure to view the `devDependencies` listing to be sure that related dependencies are installed when working with the code base. When developing and modifying Sass stylesheets, make sure to run `gulp sass:watch` to have Gulp automatically pipe changes into the published `public/` directory.