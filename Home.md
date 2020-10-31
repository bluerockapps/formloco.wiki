Formloco is an attempt to provide an open-source platform for the creation, sharing and analysis of data. In short, Open Source Data Digitalization. The project started as an experiment to help a friend and turned into a platform that can be deployed, maintained and extended as required, I hope you find useful.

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



