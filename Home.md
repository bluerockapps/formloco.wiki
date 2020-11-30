Formloco is an attempt to provide an open-source platform for the creation, sharing and analysis of data delivered in a zero to low-code environment. The project started as an experiment to help a friend and turned into a platform that can be deployed, maintained and extended as required, I hope you find useful.

# Getting Started

At its core, formloco is a form management and design system, with a few added features. 

The basis of the system is a form. A form is a structure that holds data. Forms do not store data, rather they are responsible for collecting and saving it. To collect data, we launch forms. Data is stored in a database. 

Here are some other things that you should know about our forms. 

* Forms can be shared with other people. Forms can be launched by sending a person a tokenized link or by signing into formloco. Forms can be further protected with a PIN, if required.
* Forms are comprised of controls, like text boxes and dropdown lists, file upload, etc. Each control collects data in its own unique way. And each control is configurable by you.
* Forms use lookup lists on searches and dropdowns to enforce good data entry practices. Lookup list data can be stored and managed in formloco, just like any other form or a lookup list can source its data from a connector, such as Quickbooks.
* Each form comes with a fully documented, secure API. If you don’t know what an API is, is just a fancy name for a way to access your forms and data from outside of formloco.
* Data can be imported and exported from your forms via CSV files or data can be updated real-time from other systems via the API. For example, you could have a form connected to a compressor in the field that sends pressure readings to your form on the interval of your choosing.
* Forms can be saved as templates and the imported into your form library. Each template is simply a json file that holds the meta-data required to run the form.
* Once a form has data stored to it, you cannot change its structure. You can however, update form labels and control organization. If you need to change the structure, you can simply save the form as a different version, make your changes and then publish the new form.

You may notice that when you first run formloco, you don’t have to sign up. In fact, you can run formloco locally on your computer, if you want to. This is because the system uses a local database to store form structures and data. Of course, signing in does have some benefits, such as form sharing and data backup.

Each time you sign in, any data that is stored locally is synced to the formloco cloud. In addition, any form additions or changes are also synced to the cloud. Forms are always stored locally.

# System Architecture & Technology Stack

## Libraries & Licensing
To my knowledge, all libraries used in this project use MIT (https://opensource.org/licenses/MIT) or Apache (https://www.apache.org/licenses/LICENSE-2.0) or other similar licensing approaches.

## Deployment
This project has been written to be easily deployed and maintained. It can be deployed on Windows, Linux, Apple operating systems or on a cloud provider of your choice. For more information see the [Deployment Docs](https://github.com/bluerockapps/formloco/wiki/Deployment)

## Security
The system using token-based security built based on OAuth. For more information see the [Security Docs](https://github.com/bluerockapps/formloco/wiki/Security)

The system ships with email/password authentication as well as Google, Facebook and Microsoft sign-up and authentication. In order for the third-party authentication strategies to work each provider will need to be setup and their corresponding settings need to be added to the frontend. Third-party authentication is easy turned off, if required.

## Main Modules
The system is comprised of three parts; Frontend, API and Databases. The frontend is an Angular app (https://angular.io/). The API is built using NodeJS (https://nodejs.org/en/). The system employs two databases is PostgreSQL (https://www.postgresql.org/) is used for the central data store, while indexDB (https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) is used for offline storage.  

## Frontend
The frontend consists four main functional areas; a form library, the designer, data and sharing. For more information see the [Frontend Docs](https://github.com/bluerockapps/formloco/wiki/Frontend)

The frontend is device aware and responsive. To that end there are two layout profiles built into the app, desktop and phone. The desktop profile offers all aspects of the app, while the phone profile run launch pad only.

### Form Library
The form library catalogs your forms so that you can easily create and manage your forms. Each form is represented by a card. Forms are launched and post data to the database. Forms can be published, edited and shared easily and quickly from the library.

### Designer
The form designer is a drag-n-drop interface that ships with 11 form widgets. Widgets are dragged onto the canvas where they can be organized and customized. No programming customization is accomplished by tailoring widget properties that affect how the widget looks, runs and functions. The form designer is built to be extendable, other widgets can be added by following the design patterns of the existing widgets.

### Data
Form data can be collected without signing into the system. That is, both form structures and the data is stored locally in indexDB, synchronization with the backend database occurs on sign-in. This approach allows the system to run offline.  Data can be exported or imported into the system using csv templates. Furthermore, each form comes with its own API which can be used to collect data from other sources then the form itself.

### Sharing
Form sharing can occur at two levels, the library level or at the form level. The system ships with two roles; “Admin” and “Reporter”. The role strategy has been kept simple so that the pattern can be easily understood and extended if required. Admin allows the sharing of both the form and associated data. Reporter is used to launch the shared forms to collect required data. 

Forms shared as “Admin” are actually copied to the user’s local indexDB store. This allows users to work on design at that same time. Until there is data posted to the form, the design can be modified. Once data is posted to the form the design cannot be changed as that could result in data loss. If a different version of the form is required, the existing form can be “saved as” and modified accordingly. 

Forms can only be shared if they have been published. As mentioned above, shared “Admin” forms are copied to the local indexDB. If the owner of the decides to un-publish the form, the form will be removed from shared user’s libraries upon their next sign in.

## API
The API consists of five microservices; Auth, File, Form, User and Email.  [Microservices Wiki](https://en.wikipedia.org/wiki/Microservices)

The API serves the frontend app, as well as being available for third-party public consumption. In terms of the frontend, each microservice has a corresponding client-side CRUD service. For more information see the [API Docs](https://github.com/bluerockapps/formloco/wiki/API)


## Databases
The system employs two databases, a central store and a local store. The central store runs PostgreSQL, while the local store runs indexDB. 

The central store has two categories of data, master data and tenant data. Master data is the data used to run the system. This is comprised of user information, share details and tenant information. Tenant data is comprised of form meta-data, and the form data collected. Each tenant is setup with their own database, making them more secure as well as more maintainable. Tenant databases are created dynamically upon signing up to the system.
  
The local indexDB database is used to store form meta-data and form data when not signed in. Upon signing in form meta-data and form data is synchronized with the central store. In. addition, the “Auth” microservice checks to see if anyone has shared and forms with you. If found the shared forms will show up in your form library or in your launch pad or both. For more information see the [Database Docs](https://github.com/bluerockapps/formloco/wiki/Database)


