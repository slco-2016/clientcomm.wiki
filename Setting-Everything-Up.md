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

# Deploying a secure production instance 

## Amazon AWS
You'll need to set up an EC2 instance as well as an RDS database. The EC2 server is using the AWS default Ubuntu settings. The RDS database is their Postgres default. 

The following details are what we used in Salt Lake County. These are not the configurations that are required. But, if you looking for a use case similar to what we have employed (which is about 50 daily active users and about 1000 active clients at any time), this may be appropriate for your case as well: The EC2 is a ts.micro instance. The RDS is a db.t2.medium database.

## Let's Encrypt
![Let's Encrypt image](https://github.com/slco-2016/wiki-images/blob/master/images/lets-encrypt.jpg?raw=true)
`clientcomm.org` is just a splash page for the application. The "real" application is running at a subdomain. For example, a specific county might run at `foo.clientcomm.org`. When you click login at `clientcomm.org` or whatever splash page you set up, it will then route you to this subdomain. You can decide all of this design yourself - it extends beyond the design of the application itself. All I'll say to this point is that you should use HTTPS and to set that up, you should use Let's Encrypt. Digital Ocean has a great blog post on how to do just that [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04). I should note that the automated cert renewal that is in that post does not seem to work for me. It seems that you need to restart Nginx as sudo and the cronjob that they suggest adding does not allow for that. Perhaps this is a particular limitation with AWS - I have not looked into it further. So far, it simply requires logging in once every 3 months and running `sudo nginx reload`, which I can live with.

## Installing everything
You'll need `node` to run the application and I suggest using `nvm` which is Node Version Manager to install `node v6.5.0`. `nvm` masks some complexity about node versions and let's you just run the following commands: `nvm install 6.5.0` and then `nvm use 6.5.0` and you are good to go (the latter command is not actually required - the first should automatically set the `6.5.0` version as the default.

Once you do have `node` all good to go, you can also run `node -v` in the command line to make sure that `v6.5.0` is in there.
