![ClientComm splash image](https://github.com/slco-2016/wiki-images/blob/master/images/logo-splash.png?raw=true)

# What is ClientComm
ClientComm helps improve communications between case managers and clients by automating tedious communications documentation processes, including tracking multiple communications devices (including email, text, and voice).

## ClientComm's catch phrase
Help clients navigate their requirements and graduate from pretrial or probation successfully. ClientComm makes it quick and easy to communicate with clients and document client supervision.

# How to use this wiki
This wiki is intended to be useful to both non-technical and technical users. The wiki will cover aspects of the application, how they work, and documentation regarding the underlying mechanics of the application. A high level overview of each component of the application will also be included to help interested users follow along who are not interested in the specifics of a redeploy or otherwise dealing with the mechanics of the software. 

## Additional non-technical resources
An [FAQ](https://github.com/slco-2016/clientcomm-faq) is also under construction in this same organization repository. It is linked to from within the application and should be a resource for non-technical users of the application as well.

# Install
Instructions for deploying ClientComm. Process should be pretty straightforward - the complexity is in making sure the other service integrations are up to speed. `npm install` and `bower install` will install all necessary libraries.

## Set up assistance [![Join the chat at https://gitter.im/slco-2016/clientcomm](https://badges.gitter.im/slco-2016/clientcomm.svg)](https://gitter.im/slco-2016/clientcomm?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
Need assistance setting up this tool? Questions about the application structure? Send Kuan an [email](http://kuanbutts.com/contact/), or join the [conversation on Gitter](https://gitter.im/slco-2016/clientcomm).

## Versions
The application is designed to run on Node `v6.9.1`. It has also been tested on Node `v6.5.0` and supports Node from `v6.5.0` up. `package.json` sets base versions of all libraries we are using. For our database we are using RDS instances on AWS of `PostgreSQL 9.4.5 `. Check the "Setting Everything Up" section for more details on getting the production environment (and test environment) up and running.

## Credentials
There is a file called `exampleCredentials.js` in the root directory of the repository. Modify these attributes to create your own deployment. You can view the file [here](https://github.com/slco-2016/clientcomm/blob/master/exampleCredentials.js).

```javascript
let baseProductionReadyCredentials = {

  // Boolean for keeping track of whether or not in test mode without having to use process.env
  testEnvironment: false,
  
  // BELOW: Main body of the credentials object

  // Root url, for testing something like https://16eb4a25.ngrok.io
  rootUrl: 'http://localhost:4000',

  // Twilio-related
  accountSid: '****************',
  authToken: '****************',
  twilioNum: '+12345678901',

  // Session
  sessionSecret: 'foobar',

  // For test use
  // TO DO: roll this in as a modification when in test env
  localDbUser: 'postgres',

  // Connection to production database
  db: {
    user:     'jane',
    password: 'password',
    host:     'foobar.abc123.us-west-1.rds.amazonaws.com',
  },

  // Currently we use Gmail Node library for email comms
  em: {
    password: 'gmailpassword',
  },

  // New Relic monitoring information
  newrelic: {
    key: 'abc123efg456',
  },

  mailgun: {
    apiKey: 'fake-key',
  },

  // AWS interface/access secrets
  aws: {
    accessKey: '****************',
    secretAccessKey: '****************',
  },
};

// Changes made when in test mode
const TESTENV = process.env.TESTENV;
if (TESTENV && TESTENV == 'true') {
  baseProductionReadyCredentials.testEnvironment = true;

  // Update to the test number that we use (so as to not use production Twilio phone number)
  baseProductionReadyCredentials.twilioNum = '+15671234567';
  baseProductionReadyCredentials.testRecipientNumber = '+13459057365';

  baseProductionReadyCredentials.db = {
    user:     'jane',
    password: 'password',
    host:     'foobar-staging.abc123.us-west-1.rds.amazonaws.com',
  };

  console.log('Credentials have been modified with test environment values.');
  console.log('Database being used: ' + baseProductionReadyCredentials.db.host.split('.')[0]);
}

module.exports = baseProductionReadyCredentials;
```

These attributes are modified with your own account for each of these related services (see Integrated Services section on the right menu) and what they do.

## Style guide goals
There's no order in the current build(s) and everything is a mess. Naturally, we need to fix this as soon as possible. Goal for version 4.0.0 will be the following:
- Camel case throughout (caveat: database will use underscores)
- Spaces over tabs (2 spaces for insets)
- "Class" -esque structure for databases which enable interaction and querying (all ORM functions are wrapped by class functions)