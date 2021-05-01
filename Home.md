Welcome to the pbrn-ui wiki!

This section explains the key concepts of the pbrn-ui repository :
## Table of content
* Folder structure
* Form
* axios 
* Redux

## App functionality
So far, the base features have been implemented; as requested  by the client.
### Authentication
* The user can sign-up, which will require 2 steps authentication. An email confirmation and an administrator approval if the email does not contain a valid extension (ex:@mail.mcgill.ca)
* The user can sign-in
* Post sign-in which will not allow the user to access the full service if the steps authentication are still pending
* The user can click on forget password to receive a new password via email
* The user can change manually his password if he's authenticated

### Profile
* The user will have an uncomplete profile based on the sign-up form. After that he can edit at any time his profile

### Project
* The user can create new projects by filling a form. All the fields should be mandatory except principal Investigators,co-Investigators and collaborator.
* The user should be able to edit the project information whenever he/she wants

### Home
* The user should be able to see 2 tables:
1. Personal project (i.e. any project that he/she created or involved)
2. List of all projects and users

* The user can decide to view the project by clicking on the view option. If he/she's the one who created the project then he/she can either edit/delete the project.

### Manage
* Only the admins have access to this page
* They can approve/refuse new account that don't have a desired extension (i.e. @outlook.com,@gmail.ca,etc.)
* Once approved they can assign a role to that user



