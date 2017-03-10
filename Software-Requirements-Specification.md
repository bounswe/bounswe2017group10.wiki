
* **1. User Requirements** 
    * **1.1. Sign-up** 
      * **1.1.1.** User should have two signup options  
        * **1.1.1.1.** Facebook login shall be available for registering and shall access necessary profile data.  
        * **1.1.1.2.** Sign-up form shall be available for users that are going to register without Facebook login.  
      * **1.1.2.** Users should be able to choose a unique and valid username while registering(Optional for facebook).
      * **1.1.3.** Non-Facebook users shall choose a valid password for login.  
    * **1.2. Log-in** 
      * **1.2.1.** Facebook registered users shall login via Facebook.
      * **1.2.2.** Non-Facebook users shall login with their usernames or e-mails and passwords.  
    * **1.3. User Profile** 
      * **1.3.1.** Users shall be able to update their personal information. 
      * **1.3.2.** Users shall be able to choose their interest for different type of items.
      * **1.3.3.** Users should be able to invite their friends via e-mail, whatsapp and facebook.
    * **1.4. User Types**
      * **1.4.1.** Unregistered users shall only be able to view publicly available items. 
      * **1.4.2.** Registered users shall be able to view publicly available items, add new items, comment on and upload media items.
      * **1.4.3.** Moderators shall have all the authorities that registered users have, besides they shall be able to view all the items and shall have reporting permissions.
    * **1.5. User Contribution** 
      * **1.5.1.** Users shall be able to search for Cultural Heritage Items.  
      * **1.5.2.** Users shall be able to comment on Cultural Heritage Items and Media Items.  
      * **1.5.3.** Users shall be able to comment on comments.  
      * **1.5.4.** Moderators shall be able to downvote private contents. 
      * **1.5.5.** Users shall be able to upload media items.  
      * **1.5.6.** Users shall be able to create Cultural Heritage Items.  
 

* **2. System Requirements**
  * **2.1. Functional Requirements** 
    * **2.1.1. User Interface**
      * **2.1.1.1.** It shall be in English. It doesn’t have to give service in any other language. 
      * **2.1.1.2.** It shall be able to accept the inputs consist of latin characters which is represented in ASCII table. The characters which don’t exist in ASCII table shall not be accepted. 
      * **2.1.1.3.** It shall be able to be opened via Chrome and Firefox web browsers. The other browsers will not be in consideration. 
      * **2.1.1.4.** System shall allow to update their personal information including user’s password. 
    * **2.1.2. Sign-Up**
      * **2.1.2.1** The system shall support registering via Facebook and e-mail. 
      * **2.1.2.2** The system shall ask for e-mail address, valid password and username for the users registered via e-mail. 
      * **2.1.2.3** The system shall be able to support entering username for the users registered via Facebook accout for the ones who don’t want to use Facebook username. 
    * **2.1.3. Log-in**
      * **2.1.3.1.** If the user who registered via e-mail enters password which matches with the e-mail address, the system shall log user in. 
      * **2.1.3.2.** If the user who registered via Facebook, the system shall log user in directly. 
      * **2.1.3.3.** System shall not display log-in page until user logs out, if the user logged in by using the same machine. 
      * **2.1.3.4.**System shall allow registered user to become moderator and it shall be allowed registered user to change this option any time registered user wish. 
    * **2.1.4. Search**
      * **2.1.4.1.** System shall support autocomplete feature. 
      * **2.1.4.2.** System shall allow registered and guest user to search according to labels, users and cultural heritage item’s name and location. 
    * **2.1.5. Cultural Heritage Item**
      * **2.1.5.1.** System shall define separate permissions for all items, namely, cultural heritage items, media items, annotations and comments. 
      * **2.1.5.2.** System shall allow user to add comment to each item separetely such as adding comment to cultural heritage item, adding comments to media items and adding comments to annotations.
      * **2.1.5.3.** System shall determine the hierarchy of items, cultural heritage items, media items, annotations and comments respectively. For example, if the cultural heritage item is private, system shall set its media items, annotations and comments private. 
      * **2.1.5.4.** System shall allow guest user to view publicly available cultural heritage item, its publicly available media item, its publicly available annotations and its publicly available comments. System shall not allow guest user to see any private items.
      * **2.1.5.5.** System shall allow registered users to view and add cultural heritage item, media items, annotations and comments. 
      * **2.1.5.6.** System shall set the permission of cultural heritage items, media items, annotations and comments which are added by regular registered user, private for one day and system shall change its permission to public unless they are downvoted by three moderators. 
      * **2.1.5.7.** System shall archive and delete cultural heritage item, media item, annotation and comment if moderators downvote it. 
      * **2.1.5.8.** System shall give all the rights, which regular registers have, to moderators; besides system shall give rights to moderator to view private items and to vote the items added by regular registered users. System shall close voting after a day when item is added.
    * **2.1.6. Annotations**
      * **2.1.6.1.** System shall allow to add annotations on the media item. 
      * **2.1.6.2.** System shall allow to add multiple annotations on the same area of the media item. 
      * **2.1.6.3.** System shall support only text input as annotations. 
      * **2.1.6.4.** System shall allow add link in the text of the annotation to give another media item as reference. 
      * **2.1.6.5.** System shall allow user to add comment to annotations.
      * **2.1.6.6.** System shall allow user to see the comments about these annotations if user clicks the annotation located on the media item.
    * **2.1.7. Recommendations**
      * **2.1.7.1.** System shall give recommendations to the user 
        * **2.1.7.1.1** System shall give recommendations to the user based on tags
        * **2.1.7.1.2** System shall give recommendations to the user based on item's location

  * **2.2. Non-Functional Requirements**
    * **2.2.1. Front-End Development**
      * **2.2.1.1. Android Application**
        * **2.2.1.1.1.** Android application shall be aware and make use of user's location
         * **2.2.1.1.3.** Facebook Login should be available for users, and necessary information should be retrieved from Facebook [Facebook Login Android](https://developers.facebook.com/docs/facebook-login/android)
      * **2.2.1.2. Web Application**
          * **2.2.1.2.1.** Web application shall be aware and make use of user's location
          * **2.2.1.2.2.** Facebook Login should be available for users, and necessary information should be retrieved from Facebook [Facebook Login Web](https://developers.facebook.com/docs/facebook-login/web)
      * **2.2.1.2.** Firefox Plugin (to be filled)
    * **2.2.2. Back-End Development**
      * **2.2.2.1. Database**
        * **2.2.2.1.1.** Validations(ie. constraints) shall be made both in database and application layer.
      * **2.2.2.2. Security**
        * **2.2.2.2.1.** Both application and back-end protection shall be implemented for permission system (see 2.1.3).
        * **2.2.2.2.2.** [SQLi](https://www.owasp.org/index.php/SQL_Injection) and [Xss](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)) injection attacks shall be prevented for both web application(see 2.2.1.2) and web services (see 2.2.2.4).
      * **2.2.2.3. Annotations**
        * **2.2.2.3.1.** Server shall represent Annotations in [annotation containers](https://www.w3.org/TR/annotation-protocol/#container-representations).
        * **2.2.2.3.2.** Server should allow [suggestion of annotation urls](https://www.w3.org/TR/annotation-protocol/#suggesting-an-iri-for-an-annotation) while creating an annotation.
        * **2.2.2.3.3.** Server shall allow retrieving annotations for all users.
        * **2.2.2.3.4.** Server shall allow creating annotations for only registered users.
        * **2.2.2.3.5.** Server shall allow updating and deleting annotations only if the logon user is the owner of the annotation.
        * **2.2.2.3.6.** Annotations can be flagged as spam (too much report can cause annotation to be removed).
      * **2.2.2.4. Web Service**
        * **2.2.2.4.1.** Web services shall serve data via endpoints for both Android and Web applications.
      * **2.2.2.5. Back-End Application**
        * **2.2.2.5.1.** Back-end application shall contain all the business logic including annotations (see 2.2.2.3).
      * **2.2.2.6. Availability**
        * **2.2.2.6.1.** System should be available 99.9% of the time.
        * **2.2.2.6.2.** In the case of a failure, system should recover in at most 1 hour.
      * **2.2.2.7. Reliability**
        * **2.2.2.7.1.** System's test coverage should be over 96.0% all the time.
        * **2.2.2.7.2.** Unit, integration and behaviour tests shall be written to ensure reliability.  

# Glossary
* **Cultural Heritage Item:**  Items that represent real Cultural Heritage Items, that have labels, descriptions, annotations, location and media items linked to it.
* **Annotation:**  Notes and informative comments linked to a cultural heritage item.
* **Registered User:** Users that are able to view and upload and comment on public contents, also able to add annotations.  
* **Moderator:**  A user type that can be granted to the registered users, allows them to view private contents and downvote private contents.
* **Downvote:** A tool to determine the contents, that are are inappropriate, incorrect or improper  
* **Guest User:**  Non-registered users, who can only view public items.  
* **Permission:**  Right to view or edit items.
* **Public Item:**  Item can be viewed by all users, but can only be edited by registered users.  
* **Private Item:**  Items that are newly updated by belong to this permission group. They can be viewed by moderators  
* **Media Item:** Items that contain either a video, an image or an audio about a Cultural Heritage Item.
* **Valid Password:** Password that contains at least one capital letter, one number and 7 characters.
* **Labels:** Labels are tags that specify the Cultural Heritage Item: For a building it can be: "Byzantine" , "Baroque" or "Medieval", in order to make searching by content easier.
* **Regular Registered Users:** Registered user - Moderator.