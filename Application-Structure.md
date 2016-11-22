# Backend
The application backend exists within the `app/` directory in root. Within `app/`, lies 5 JavaScript files and four folders. The root `.js` files are related to starting up the server and handling (and directing) requests. `lib/` is a library folder for specific tasks that is referenced by the Controllers. 

## Main `app.js` file
If you look in the `app/app.js` file you will see that secrets, dependencies, and then configuration variables are first set. After that, there is a section where each request in run through a bunch of middleware functions. These all exist within the `middleware.js` file in the `app/` directory. These are tools that are used for nearly every request as well as setting local variables for the request (for example, who is the user and client that have information being retrieved about them).

After the `middleware.js` functions have all been run, then all the Controllers are set. 