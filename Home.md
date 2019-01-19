# Quartz scheduler UI with Grails3- Angular6-Hibernate ORM CRUD Web Application Example

Describe your new note here.
This source code is part of Grails 3.3.6 Angular 6 Profile CRUD Web Application Example

This time we are using Angular 6 as the separate application that will access or integrate with Grails 3 application by accessing the RESTful web service. So, there will be 2 application run at the same time on the same machine using the different port.

As usual, we provide the tutorial from scratch. We have to prepare the following environment, frameworks, and modules:

- Grails 3.3.6
- Node.js (recommended stable version)
- Angular CLI

For the database, we will be using default generated Grails 3 in-memory database using HSQLDB or H2. Now, let start the journey.

1. Install and Create Grails 3 Application

After you download the latest stable Grails 3.3.6. On Windows you can extract to your local disk then add it in environment variables so, it will easy to call using the command line. On Mac or Linux, you can install it using SDKMAN. Open the terminal then type this command to install the latest Grails 3.3.6.

> `sdk install grails 3.3.6`

If grails installed successfully, now you can go to your Grails projects folder. Type this command on the terminal or command line to create new Grails 3 application with Angular profiles.

> `grails create-app grails-angular --profile angular`

That command will create a new Grails 3 application and Angular 4 profiles with the application name `grails-angular`. Now, go to the newly generated `grails-angular` folder.

> `cd ./grails-angular`

To run the Grails 3 and Angular 6 application separately run this commands.

> `./gradlew server:bootRun`

> `./gradlew client:bootRun`

Grails 3 run on the server and Angular 4 run as the client. To run both of them parallel, use this command.

> `./gradlew bootRun --parallel`

Next, check the running Grails 3 and Angular application on the browser by going to this address `http://localhost:4200` for Angular 4 application and `http://localhost:8080` for Grails 3 application. Now, you can see this page in the browser.

Grails 3 Angular 6 Profile CRUD Web Application Example - Grails 3 Angular Profiles Page

Grails 3 Angular 6 Profile CRUD Web Application Example - Server Page

As you can see, now Grails 3 page use `json-view` instead of the HTML page. So, the result will be a JSON response.

Now, test again the application by running both client and server after back to the parent folder.

> `cd ..`

> `./gradlew bootRun --parallel`
