# Project Requirements

* **1.** User Requirements
* **2.** System Requirements
  * **2.1.** Functional Requirements
    * **2.1.1.** User
      * **2.1.1.1.** Unregistered users can view everything that is publicly available (see 1.3).
      * **2.1.1.2.** Registered Users: can add cultural heritage item entries (see 1.2), view, edit.
        * **2.1.1.2.1.** Regular registered user can only see publicly available items.
        * **2.1.1.2.2.** Superusers can see all the items.
      * **2.1.1.3.** Profile Settings
    * **2.1.2.** Cultural Heritage Item
      * **2.1.2.1.** Has description.
      * **2.1.2.2.** Has media items attached to it.
        * **2.1.2.2.1.** One of the media items can be chosen to represent post (ie. main image).
        * **2.1.2.2.2.** Has annotations.
      * **2.1.2.3.** Has location data linked to it.
      * **2.1.2.4.** Has permissions (see 1.3).
    * **2.1.3.** Permissions
      * **2.1.3.1.** Public: item can be viewed by all users, but can only be edited by registered users.
      * **2.1.3.2.** Private: items that are newly updated by belong to this permission group. They can be viewed by superusers (see 1.1.2.2).
    * **2.1.4.** Authentication
      * **2.1.4.1.** Registration
      * **2.1.4.2.** Login
  * **2.2.** Non-Functional Requirements
    * **2.2.1.** Front-End Development
      * **2.2.1.1.** Android Application
          * **2.2.1.1.1.** Google Maps Geolocation JavaScript API shall be used to retrieve users and items location. [Geolocation](https://developers.google.com/maps/documentation/javascript/geolocation)
          * **2.2.1.1.2.** Necessary data should be retrieved from web-service as JSON (see 2.2.5.2). 
          * **2.2.1.1.3.** Facebook Login should be available for users, and necessary information should be retrieved from facebook [Facebook Login Android](https://developers.facebook.com/docs/facebook-login/android)
      * **2.2.1.2.** Web Application 
          * **2.2.1.2.1.** Google Maps Geolocation JavaScript API shall be used to retrieve users and items location. [Geolocation](https://developers.google.com/maps/documentation/javascript/geolocation)
          * **2.2.1.2.2.** Necessary data should be retrieved from web-service as JSON (see 2.2.5.2). 
          * **2.2.1.2.3.** Facebook Login should be available for users, and necessary information should be retrieved from facebook [Facebook Login Web](https://developers.facebook.com/docs/facebook-login/web)
    * **2.2.2.** Back-End Development
      * **2.2.2.1.** Database
        * **2.2.2.1.1.** Validations(ie. constraints) shall be made both in database and application layer.
      * **2.2.2.2.** Security
        * **2.2.2.2.1.** Both application and back-end protection shall be implemented for permission system (see 1.3).
        * **2.2.2.2.2.** [Xss](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)) shall be prevented for web application.
        * **2.2.2.2.3.** [SQLi](https://www.owasp.org/index.php/SQL_Injection) shall be prevented for both web application(see 2.1.2) and web services (see 2.2.4).
      * **2.2.2.3.** Annotations
        * **2.2.2.3.1.** Server shall represent Annotations in [annotation containers](https://www.w3.org/TR/annotation-protocol/#container-representations).
        * **2.2.2.3.2.** Server should allow [suggestion of annotation urls](https://www.w3.org/TR/annotation-protocol/#suggesting-an-iri-for-an-annotation) while creating an annotation.
        * **2.2.2.3.3.** Server shall allow retrieving annotations for all users.
        * **2.2.2.3.4.** Server shall allow creating annotations for only registered users.
        * **2.2.2.3.5.** Server shall allow updating and deleting annotations only if the logon user is the owner of the annotation.
        * **2.2.2.3.6.** Annotations can be flagged as spam (too much report can cause annotation to be removed).
      * **2.2.2.4.** Web Service
        * **2.2.2.4.1.** Web services shall serve data via endpoints in JSON format.
        * **2.2.2.4.2.** REST best practices shall be used while serving JSON.
        * **2.2.2.4.3.** [jsonapi spec](http://jsonapi.org/) shall be used for standardisation of responses.
      * **2.2.2.5.** Back-End Application
        * **2.2.2.5.1.** Application webservice should serve JSON data via [json-api adapter of ActiveModelSerializers](https://github.com/rails-api/active_model_serializers#high-level-behavior).
        * **2.2.2.5.2.** Application shall contain all the business logic including annotations (see 2.2.3).