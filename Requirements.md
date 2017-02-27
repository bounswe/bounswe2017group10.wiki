# Project Requirements

* **1.** User Requirements  
 * **1.1.** Sign-up  
   * **1.1.1.** User should have two login options  
     * **1.1.1.1.** Facebook login shall be available for registering and shall access necessary profile data.  
      * **1.1.1.2.** Sing-up form shall be available for users that are going to register without Facebook login.  
    * **1.1.2.** Users should be able to choose a unique and valid username while registering(Optional for facebook).
    * **1.1.3.** Non-Facebook users shall choose a valid password for login.  
 * **1.2.** Login  
   * **1.2.1.** Facebook registered users shall login via Facebook.
    * **1.2.2.** Non-Facebook users shall login with their usernames or e-mails and passwords.  
 * **1.3.** User Profile  
   * **1.3.1.** Users shall be able to update their personal information. 
    * **1.3.2.** Users shall be able to update their interest for different type of items.
     * **1.3.3.** Users should be able to invite their friends via e-mail, whatsapp and facebook.
 * **1.4.** User Types  
    * **1.4.1.** Unregistered users shall only be able to view publicly available items. 
    * **1.4.2.** Registered users shall be able to view publicly available items, add new items, comment on and upload media items.
    * **1.4.3.** Moderators shall have all the authorities that registered users have, besides they shall be able to view all the items and shall have reporting permissions.
 * **1.5.** User Contribution  
    * **1.5.1.** Users shall be able to search for Cultural Heritage Items.  
    * **1.5.2.** Users shall be able to comment on Cultural Heritage Items and Media Items.  
    * **1.5.3.** Users shall be able to comment on comments.  
    * **1.5.4.** Moderators shall be able to downvote private contents.  
    * **1.5.5.** Registered users shall be able to like comments.  
    * **1.5.6.** Users shall be able to upload media items.  
    * **1.5.7.** Users shall be able to create Cultural Heritage Items.  
 

* **2.** System Requirements
  * **2.1.** Functional Requirements
    * **2.1.1.** User
      * **2.1.1.1.** Unregistered users can view everything that is publicly available (see 2.1.3).
      * **2.1.1.2.** Registered Users: can add cultural heritage item entries (see 2.1.2), view, edit.
        * **2.1.1.2.1.** Regular registered user can only see publicly available items.
        * **2.1.1.2.2.** Moderators can see all the items.
      * **2.1.1.3.** Profile Settings
    * **2.1.2.** Cultural Heritage Item
      * **2.1.2.1.** Has description.
      * **2.1.2.2.** Has media items attached to it.
        * **2.1.2.2.1.** One of the media items can be chosen to represent post (ie. main image).
        * **2.1.2.2.2.** Has annotations.
      * **2.1.2.3.** Has location data linked to it.
      * **2.1.2.4.** Has permissions (see 2.1.3).  
       * **2.1.2.4.** Has Labels.

    * **2.1.3.** Permissions
      * **2.1.3.1.** Public: item can be viewed by all users, but can only be edited by registered users.
      * **2.1.3.2.** Private: items that are newly updated by belong to this permission group. They can be viewed by moderators (see 2.1.1.2.2).
    * **2.1.4.** Authentication
      * **2.1.4.1.** Registration
      * **2.1.4.2.** Login
  * **2.2.** Non-Functional Requirements
    * **2.2.1.** Front-End Development
      * **2.2.1.1.** Android Application
          * **2.2.1.1.1.** Android application shall be aware and make use of user's location
          * **2.2.1.1.3.** Facebook Login should be available for users, and necessary information should be retrieved from Facebook [Facebook Login Android](https://developers.facebook.com/docs/facebook-login/android)
      * **2.2.1.2.** Web Application 
          * **2.2.1.2.1.** Web application shall be aware and make use of user's location
          * **2.2.1.2.2.** Facebook Login should be available for users, and necessary information should be retrieved from Facebook [Facebook Login Web](https://developers.facebook.com/docs/facebook-login/web)
      * **2.2.1.2.** Firefox Plugin (to be filled)
    * **2.2.2.** Back-End Development
      * **2.2.2.1.** Database
        * **2.2.2.1.1.** Validations(ie. constraints) shall be made both in database and application layer.
      * **2.2.2.2.** Security
        * **2.2.2.2.1.** Both application and back-end protection shall be implemented for permission system (see 2.1.3).
        * **2.2.2.2.2.** [SQLi](https://www.owasp.org/index.php/SQL_Injection) and [Xss](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)) injection attacks shall be prevented for both web application(see 2.2.1.2) and web services (see 2.2.2.4).
      * **2.2.2.3.** Annotations
        * **2.2.2.3.1.** Server shall represent Annotations in [annotation containers](https://www.w3.org/TR/annotation-protocol/#container-representations).
        * **2.2.2.3.2.** Server should allow [suggestion of annotation urls](https://www.w3.org/TR/annotation-protocol/#suggesting-an-iri-for-an-annotation) while creating an annotation.
        * **2.2.2.3.3.** Server shall allow retrieving annotations for all users.
        * **2.2.2.3.4.** Server shall allow creating annotations for only registered users.
        * **2.2.2.3.5.** Server shall allow updating and deleting annotations only if the logon user is the owner of the annotation.
        * **2.2.2.3.6.** Annotations can be flagged as spam (too much report can cause annotation to be removed).
      * **2.2.2.4.** Web Service
        * **2.2.2.4.1.** Web services shall serve data via endpoints for both Android and Web applications.
      * **2.2.2.5.** Back-End Application
        * **2.2.2.5.1.** Back-end application shall contain all the business logic including annotations (see 2.2.2.3).
      * **2.2.2.6.** Availability
        * **2.2.2.6.1.** System should be available 99.9% of the time.
        * **2.2.2.6.2.** In the case of a failure, system should recover in at most 1 hour.
      * **2.2.2.7.** Reliability
        * **2.2.2.7.1.** System's test coverage should be over 96.0% all the time.
        * **2.2.2.7.2.** Unit, integration and behavior tests shall be written to ensure reliability.  

# Glossary
* **Cultural Heritage Item:**  Items that represent real Cultural Heritage Items, that have labels, descriptions, annotations, location and media items linked to it.
* **Annotation:**  Notes and informative comments linked to a cultural heritage item.
* **Registered User:** Users that are able to view and upload and comment on public contents, also able to add annotations.  
* **Moderator:**  A user type that can be granted to the registered users, allows them to view private contents and downvote private contents.
* **Downvote:** A tool to determine the contents, that are are inappropriate, incorrect or improper  
* **Guest User:**  Non-registered users, who can only view public items.  
* **Permission:**  Visibility and editebility of items.
* **Public Item:**  Item can be viewed by all users, but can only be edited by registered users.  
* **Private Item:**  Items that are newly updated by belong to this permission group. They can be viewed by moderators  
* **Media Item:** Items that contain eighter a video, an image or an audio about a Cultural Heritage Item.
* **Valid Password:** Password that contains at least one capital letter, one number and 7 characters.
* **Labels:** Labels are tags that specify the Cultural Heritage Item: For a building it can be: "Byzantine" , "Baroque" or "Medieval", in order to make searching by content easier.
* **Regular Registered Users:** Registered user - Moderator.