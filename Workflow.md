The application is being built using the [MEAN Stack](http://mean.io/) (MongoDB ExpressJS AngularJS node.js) which sync well together and also allow using JavaScript across the whole stack. They are useful for quickly scaffolding out applications but also work well for Single Page Applications and anything not too CPU intensive.

## Backend

The back end is built on top of a MongoDB database using Node with it's powerful [ExpressJS](http://expressjs.com/en/index.html) framework. As of now there are 3 collections in the MongoDB schema, for Users, Posts and Comments.

API endpoints have been created for basic CRUD operations on the MongoDB database. The Schema for MongoDB is modeled using [Mongoose](http://mongoosejs.com/) which is a well known ORM for node.js applications. Routes for the endpoints were then created using ExpressJS.
The routes are authenticated using [JSON Web Tokens (JWT)](http://jwt.io/) which have [an advantage over session based authentication](https://scotch.io/tutorials/the-ins-and-outs-of-token-based-authentication). 

## Frontend

The front end is built with [AngularJS](https://angularjs.org/) using the API created. The data is retrieved using Angular Services. These services are then called by Controllers where necessary functions are written for using in the front-end. Angular's powerful two-way data-binding allows us to update the View by making any changes in the Model and vice versa. Dependency injection allows us to inject necessary functionality for any Controller or Service being written.

We store the JWT given by the Back end in the browser's local storage and it is sent along with every request sent to the server to authenticate the user. [Bootstrap](http://getbootstrap.com/) is being used for quick styling and will be accompanied by [SASS](http://sass-lang.com/) in a bit. 

## TO DO
* Comments and Unlike for Posts and in a view with multiple posts.
* Better Styling
* Unit Testing
* Gulp and Bower for dependencies
* Adding Categories/Subjects for people to vent about
* Making an actual site out of this
* Better Controller organization
* Image Posts


   