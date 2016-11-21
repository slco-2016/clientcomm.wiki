# What is ClientComm
ClientComm helps improve communications between case managers and clients by automating tedious communications documentation processes, including tracking multiple communications devices (including email, text, and voice).

## ClientComm's catch phrase
Help clients navigate their requirements and graduate from pretrial or probation successfully. ClientComm makes it quick and easy to communicate with clients and document client supervision.

# How to use this wiki
This wiki is intended to be useful to both non-technical and technical users. The wiki will cover aspects of the application, how they work, and documentation regarding the underlying mechanics of the application. A high level overview of each component of the application will also be included to help interested users follow along who are not interested in the specifics of a redeploy or otherwise dealing with the mechanics of the software. 

## Additional non-technical resources
An [FAQ](https://github.com/slco-2016/clientcomm-faq) is also under construction in this same organization repository. It is linked to from within the application and should be a resource for non-technical users of the application as well.

# Install
Instructions for deploying ClientComm.

## Set up assistance [![Join the chat at https://gitter.im/slco-2016/clientcomm](https://badges.gitter.im/slco-2016/clientcomm.svg)](https://gitter.im/slco-2016/clientcomm?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
Need assistance setting up this tool? Questions about the application structure? Send Kuan an [email](http://kuanbutts.com/contact/), or join the [conversation on Gitter](https://gitter.im/slco-2016/clientcomm).

## Versions
The application is designed to run on Node `v6.9.1`. It has also been tested on Node `v4.4.7` and supports Node from `v4.4.7` up. `package.json` sets base versions of all libraries we are using. For our database we are using RDS instances on AWS of `PostgreSQL 9.4.5 `. 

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

## Services that ClientComm employs
Listed below is each external service that ClientComm uses and a brief overview of how it is incorporated in the application.

### Gmail
Gmail is used for sending out reminders. We should move this over to the Mailgun service we also use but, presently, we use Node's `nodemailer` to facilitate integration with a Gmail account. In the case of ClientComm implementations from Code for America currently, the account being used is `clientcomm@codeforamerica.org`. In order to enable `nodemailer` to use the account, we set the email address to allow for lower security per [these instructions](https://support.google.com/accounts/answer/6010255?hl=en). The access parameters are set in that `credentials.js` file, under em (for email).

### Twilio
This is how we send and receive text messages, facilitate voice calls, and route inbound calls to storage in S3 (AWS). Twilio related items are listed in the `exampleCredentials.js` file under the `Twilio-related` comment. Under the test environment modifications in that file, the `twilioNum` and `testRecipientNumber` numbers are hard coded. You will need to modify these to ones of your own setting as well to make sure that your tests run correctly and don't send to a random number. On Twilio's side, you will need to make sure that you route numbers to the correct endpoints. Our `ngrokServer.js` (to be described in further detail later) currently only updates the attributes for Mailgun (because of the trickiness of doing it manually) while we rely on the developer to manually update the Twilio endpoints when running tests or deploying, etc. [Here's](https://support.twilio.com/hc/en-us/articles/223132327-How-do-I-assign-my-Twilio-number-to-my-Voice-application-) a place to get started learning about how to hook up your Twilio number to an application.

### Mailgun
Mailgun allows us to enable users to send and receive emails with their clients. The `credentials.js` file Mailgun settings are set under the `mailgun` key (just the `apiKey`). You can view the [emails controller](https://github.com/slco-2016/clientcomm/blob/master/app/controllers/emails.js) to see how Mailgun send information into ClientComm. Emails are automatically created for users and their structure can be seen in the [Users model](https://github.com/slco-2016/clientcomm/blob/master/app/models/users.js) under the method `findByClientCommEmail`. The Mailgun email address is established by combining the users email account with their host, concatenated by a period. For example, if Jane Doe had email `jdoe@example.org`, then her ClientComm email would be `jdoe.example@clientcomm.org`. `clientcomm.org` is being used for the production ClientComm application currently. This part would change depending on your Mailgun configuration.

### Crisp
[Crisp](https://crisp.im/en/) is a service very similar to Intercom. The reason we opted for Crisp is because it has a free tier. Whenever possible, we have tried to use free tools to show "how much" can be created from just free and available services online. Crisp is rendered only if the user is logged in, in which case `SESSION_USER` contains unique information about the user that is used to track communications with that individual.

```
// RENDER Crisp.im IF USER LOGGED IN
if (SESSION_USER) {
  CRISP_WEBSITE_ID = "54a27220-22bc-4baa-9756-ce636cd6f3de";
  (function() {
    d = document;
    s = d.createElement("script");
    s.src="https://client.crisp.im/l.js";
    s.async=1;
    d.getElementsByTagName("head")[0].appendChild(s);
  })();
}
```

![Crisp chat box](https://raw.githubusercontent.com/slco-2016/wiki-images/master/images/crisp-chat.png)
Above: Crisp chat box when fully opened. Looks very similar to Intercom. The free tier has been sufficient for handling the amount of inbound volume we have experienced with Salt Lake (about 40 average users per day create ~1-2 messages inbound on average per day). 

