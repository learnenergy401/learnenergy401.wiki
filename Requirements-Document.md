https://docs.google.com/a/ualberta.ca/document/d/1VIfRxE4C2tz9-XLGH3e-h8fQyBDEg6QHyacKwfGdOBM/edit?usp=sharing

##Project Overview:

This project plans to provide an environment where educational providers, known as vendors can list details about a course they want to provide. We also have users, known as purchasers that can browse the courses uploaded by the vendor. This system will allow vendors to upload courses for potential purchasers to express interest or provide proposals for the course. The project will be mainly for users who are in the educational field. Vendors are given an environment where they can upload courses for potential purchasers to browse. Purchasers will be given an environment where they can easily search courses and purchase them. Users know as additional resources will be able to have their website listed on the LearnEnergy website. Administration users will be able to see what purchasers have created proposals to vendors and can verify accounts being created.

##Project Glossary:

* __Purchaser:__ The base user, these users can browse for courses and are given the potential to express interest or submit a proposal 

* __Vendor:__ Uploader of courses, accounts that are given permission to upload course details

* __Admin:__ oversees the website, can verify accounts, receive notifications on EOIs and RFPs

* __Additional Resource:__ will be able to have their website list on the LearnEnergy website as an “additional resource”

* __Expression of Interest (EOI):__ Users who check this on the course will notify the vendor of that course that the user is interested in their coue

* __Request For Proposal (RPF):__ Users who submit proposals are given a form where they can fill out to purchase a course

##Storyboarding:



##Use Case Diagram:

![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%20Images/Screen%20Shot%202016-09-30%20at%201.50.16%20PM.png)

From the use case diagram we see our main users of the system (purchaser, buyer, admin) and what user interactions they are able to make on the system. Purchasers can search for courses request EOIs or RPFs and accept or decline transactions between the vendor for courses.. Vendors can create courses and respond to purchaser requests. Admins receive notifications on activities that other users are doing on the site. And can accept or decline new users wanting an account. Additional resources can register to have their website on the website.

##User Stories:

###As A Vendor:
####1.0 I want to be able to create an account, login, and logout.
Use Case Name: VendorAccount

Participant(s): vendor
Goal: The vendor can login and out after making an account.
Trigger: user clicks login and creates an account or logins in if they already have an account.
Precondition: user wants to create an account.
Postcondition: An account is made and the user has access to their profile

General Flow:
1. User selects login
2. Login or create account
3. User logs in
4. User clicks logout to logout when ready.

Exceptions:
1. Cannot create account: Display an error message (Unable to create account) 
2. User already exists

Tests:
1.1 Was an account made.
1.2 could you login or logout

