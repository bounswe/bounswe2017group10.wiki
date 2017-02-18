# Project Requirements

* **1.** Functional Requirements
  * **1.1.** User
    * **1.1.1.** Unregistered users can view everything that is publicly available (see permissions)
    * **1.1.2.** Registered Users: can add cultural heritage item entries (see 1.2), view, edit.
      * **1.1.2.1.** Regular registered user can only see publicly available items.
      * **1.1.2.2.** Superusers can see all the items.
    * **1.1.3.** Profile Settings
  * **1.2.** Cultural Heritage Item
    * **1.2.1.** Has description
    * **1.2.2.** Has media items attached to it
      * **1.2.2.1.** One of the media items can be chosen to represent post (ie. main image)
      * **1.2.2.2.** Has annotations
    * **1.2.3.** Has location data linked to it
    * **1.2.4.** Has permissions (see 1.3)
  * **1.3.** Permissions
    * **1.3.1.** Public: item can be viewed by all users, but can only be edited by registered users.
    * **1.3.2.** Private: items that are newly updated by belong to this permission group. They can be viewed by superusers (see 1.1.2.2)
  * **1.4.** Authentication
    * **1.4.1.** Registration
    * **1.4.2.** Login
* **2.** Non-Functional Requirements
  * **2.1.** Front-End Development
    * **2.1.1.** Android Application (to be filled)
    * **2.1.2.** Web Application (to be filled)
  * **2.2.** Back-End Development
    * **2.2.1.** Database
      * **2.2.1.1.** PostgreSQL should be used as the database driver
      * **2.2.1.2.** Validations(ie. constraints) shall be made both in database and application layer
      * **2.2.1.3.** ActiveRecord ORM should be used (Ruby on Rails framework makes use of it, see 2.2.5.1)
    * **2.2.2.** Security
      * **2.2.2.1.** Both application and back-end protection shall be implemented for permission system (see 1.3).
      * **2.2.2.2.** [Xss](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)) shall be prevented for web application
      * **2.2.2.3.** [SQLi](https://www.owasp.org/index.php/SQL_Injection) shall be prevented for both web application(see 2.1.2) and web services(see 2.2.4)
    * **2.2.3.** Annotations (to be filled)
    * **2.2.4.** Web Service
      * **2.2.4.1.** Web services shall serve data via endpoints in JSON format
      * **2.2.4.2.** REST best practices shall be used while serving JSON.
      * **2.2.4.3.** [jsonapi spec](http://jsonapi.org/) shall be used for standardisation of response bodies
    * **2.2.5.** Back-End Application
      * **2.2.5.1.** Application should be written in Ruby, with Ruby on Rails framework
      * **2.2.5.1.** Application should serve json via [json-api adapter of ActiveModelSerializers](https://github.com/rails-api/active_model_serializers#high-level-behavior)