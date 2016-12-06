
## Services that ClientComm employs
Listed below is each external service that ClientComm uses and a brief overview of how it is incorporated in the application.

### Gmail
Gmail is used for sending out reminders. We should move this over to the Mailgun service we also use but, presently, we use Node's `nodemailer` to facilitate integration with a Gmail account. In the case of ClientComm implementations from Code for America currently, the account being used is `clientcomm@codeforamerica.org`. In order to enable `nodemailer` to use the account, we set the email address to allow for lower security per [these instructions](https://support.google.com/accounts/answer/6010255?hl=en). The access parameters are set in that `credentials.js` file, under em (for email).

### Twilio
This is how we send and receive text messages, facilitate voice calls, and route inbound calls to storage in S3 (AWS). Twilio related items are listed in the `exampleCredentials.js` file under the `Twilio-related` comment. Under the test environment modifications in that file, the `twilioNum` and `testRecipientNumber` numbers are hard coded. You will need to modify these to ones of your own setting as well to make sure that your tests run correctly and don't send to a random number. On Twilio's side, you will need to make sure that you route numbers to the correct endpoints. Our `ngrokServer.js` (to be described in further detail later) currently only updates the attributes for Mailgun (because of the trickiness of doing it manually) while we rely on the developer to manually update the Twilio endpoints when running tests or deploying, etc. [Here's](https://support.twilio.com/hc/en-us/articles/223132327-How-do-I-assign-my-Twilio-number-to-my-Voice-application-) a place to get started learning about how to hook up your Twilio number to an application.

#### Estimate costs for Salt Lake County deployment
Current costs for Twilio are about $100 per month (generously). Costs could increase more significantly if voice calls become more common but, for now, texts remain very low cost and growth in that sector does not necessarily convert to substantial increases in cost for Twilio API services.

### Mailgun 
Mailgun allows us to enable users to send and receive emails with their clients. The `credentials.js` file Mailgun settings are set under the `mailgun` key (just the `apiKey`). You can view the [emails controller](https://github.com/slco-2016/clientcomm/blob/master/app/controllers/emails.js) to see how Mailgun send information into ClientComm. Emails are automatically created for users and their structure can be seen in the [Users model](https://github.com/slco-2016/clientcomm/blob/master/app/models/users.js) under the method `findByClientCommEmail`. The Mailgun email address is established by combining the users email account with their host, concatenated by a period. For example, if Jane Doe had email `jdoe@example.org`, then her ClientComm email would be `jdoe.example@clientcomm.org`. `clientcomm.org` is being used for the production ClientComm application currently. This part would change depending on your Mailgun configuration.

### Keen.io
Keen is used to track use of the ClientComm. Use should easily stay under the 10,000 event threshold before you need to pay for the service. If you do need to go above the threshold, the cost is $20 per month for the 100,000 threshold, which remains quite reasonable. One of the main uses for Keen in the app is to track user time spent in the application. On the main dashboard for administrators, they can see how long users spent logged in on the site, which is information queried via Keen's API. In addition, Keen is regularly used to test what aspects of the application are and are not being used. Keen's utilization is bundled in [this file](https://github.com/slco-2016/clientcomm/blob/master/public/js/keen.js). The `projectId` and `writeKey` need to be replaced. In the future, these will be moved to the `credentials.js` file.

#### Estimate costs for Salt Lake County deployment
ClientComm in Salt Lake County uses within the 50k - 100k range for recorded events (all of which are related to either page views or to duration/time spent on pages). The service is free below 50k and $20 per month within the range we fall in. I do not predict the cost rising significantly for this service in the future.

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


### New Relic
[New Relic](https://newrelic.com/) is a terrific monitoring tool. With about 2 lines of code it'll monitor your front and back end and give you insightful analyses about what database queries and page loads take the longest, are the least performant. Terrific stuff, I highly recommend it. We use the free tier at the moment, and the account parameters are set in the `credentials.js` file in root.
