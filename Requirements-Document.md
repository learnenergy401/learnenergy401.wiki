https://docs.google.com/a/ualberta.ca/document/d/1VIfRxE4C2tz9-XLGH3e-h8fQyBDEg6QHyacKwfGdOBM/edit?usp=sharing

##Project Overview:

This project plans to provide an environment where educational providers, known as vendors can list details about a course they want to provide. We also have users, known as purchasers that can browse the courses uploaded by the vendor. This system will allow vendors to upload courses for potential purchasers to express interest or provide proposals for the course. The project will be mainly for users who are in the educational field. Vendors are given an environment where they can upload courses for potential purchasers to browse. Purchasers will be given an environment where they can easily search courses and purchase them. Users know as additional resources will be able to have their website listed on the LearnEnergy website. Administration users will be able to see what purchasers have created proposals to vendors and can verify accounts being created.

##Project Glossary:

* __Purchaser:__ The base user, these users can browse for courses and are given the potential to express interest or submit a proposal 

* __Vendor:__ Uploader of courses, accounts that are given permission to upload course details

* __Admin:__ oversees the website, can verify accounts, receive notifications on EOIs and RFPs

* __Additional Resource:__ will be able to have their website list on the LearnEnergy website as an “additional resource”

* __Expression of Interest (EOI):__ Users can send out EOIs to vendors of their choice to show they are interested in custom training.

* __Request For Proposal (RPF):__ Users can send out RFPs to vendors of their choice to request for custom training with details about what they would like.

Note EOIs and RFPs are used only if the purchaser is interested in getting custom training.

##Storyboarding:

See Fluid Storyboard UI wiki page.

##Use Case Diagram:

![](https://github.com/learnenergy401/learnenergy401/blob/master/Document%20Images/Screen%20Shot%202016-09-30%20at%201.50.16%20PM.png)

From the use case diagram we see our main users of the system (purchaser, buyer, admin) and what user interactions they are able to make on the system. Purchasers can search for courses request EOIs or RPFs and accept or decline transactions between the vendor for courses.. Vendors can create courses and respond to purchaser requests. Admins receive notifications on activities that other users are doing on the site. And can accept or decline new users wanting an account. Additional resources can register to have their website on the website.

##User Stories:

###As A Vendor:

####__1.0 I want to be able to create an account, login, and logout__
    
Use Case Name: VendorAccount

Participant(s): vendor

Goal: The vendor can login and out after making an account.  

Trigger: user clicks login and creates an account or logins in if they already have an account.

Precondition: there is a webpage to allow for a user to signup and login/logout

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


####__1.1 I want to be able to add courses__

Use Case Name: AddCourse

Participant(s): vendor

Goal: The vendor can add courses to their profile

Trigger: user heads to there profile and clicks add course

Precondition: there is a portion on the users profile webpage that lets them add courses

Postcondition: a course is added to their profile as is visible on the website

General Flow:

1. User goes to profile

2. Clicks add course

3. Adds details on course

4. Submits course to their profile

Exceptions:

1. Cannot create course: Display an error message (Unable to create course) 

Tests:

1.1 Was a course made.


####__1.2 I want to be able to add details about my course__
	
Use Case Name: AddCourseDetails

Participant(s): vendor

Goal: The vendor can add course details to their courses

Trigger: user heads to there profile and clicks edit courses

Precondition: there is a form on the creation course page to enter in details

Postcondition: course details is added

General Flow:

1. User goes to profile

2. Clicks edit course

3. Adds details on course

4. Submits course to their profile

Exceptions:

1. Cannot edit course: Display an error message (Unable to edit course) 

Tests:

1.1 Was a course detail made.

1.2 Can I add details, images, videos, pdfs to my course?


####__1.3 I want to be able to edit details about my course__
	
Use Case Name: EditCourseDetails

Participant(s): vendor

Goal: The vendor can edit course details

Trigger: user heads to there profile and clicks edit course

Precondition: there is already a created course which can be edited

Postcondition: a course is edited with new details

General Flow:

1. User goes to profile

2. Clicks edit courses

3. Edit details on course

4. Submits course to their profile

Exceptions:

1. Cannot edit course: Display an error message (Unable to edit course) 

Tests:

1.1 Was a course detail made.

1.2 Can I take an existing course, edit the details and save it?


####__1.4 I want to have marketing tools for courses__
	
Use Case Name: CourseMarketTools

Participant(s): vendor

Goal: The vendor can use marketing tools for their courses

Trigger: user heads to there profile and clicks marketing tools.

Precondition: there are extra options in the website that allow the user to have marketing tools

Postcondition: a course is marketed using the tools given

General Flow:

1. User goes to profile

2. Clicks on marketing tools

3. Selects what marketing tools to use

4. Course is marketed/advertised

Exceptions:

1. Cannot market course: Display an error message (Unable to market course) 

Tests:

1.1 Was a course marketed.

1.2 Can I add videos, images to the marketing area of the course page and vendor page?


####__1.5 I want to add tags to my course__
	
Use Case Name: AddCourseTag

Participant(s): vendor

Goal: The vendor can add tags to their courses

Trigger: user heads to there profile and clicks edit course and adds tags

Precondition: during the creation of a course, there is an area on the webpage that allows a user to add tags (up to 5)

Postcondition: tags are added to their course

General Flow:

1. User goes to profile

2. Clicks edit course

3. Adds tags on course

4. Submits course to their profile

Exceptions:

1. Cannot add tags to course: Display an error message (Unable to tags to course) 

Tests:

1.1 Were tags added to the course.

1.2 Can I add tags from a dropdown menu with specific tags to my course?


####__1.6 I want to be able to view other vendors__
	
Use Case Name: ViewVendors

Participant(s): vendor

Goal: The vendor can view other vendors

Trigger: user browses vendors

Precondition: there are other vendors in the database that show up on the website

Postcondition: user is able to view vendors

General Flow:

1. User logs in

2. Clicks browse

3. Browse by vendor

4. List of vendors displayed

Exceptions:

1. Cannot view vendors: Display an error message (Unable to view vendors) 

Tests:

1.1 Was a list generated

1.2 Am I able to view other venders on the website?


####__1.7 I want to be able to view all the purchasers who are taking the course__

Use Case Name: ViewParticipants

Participant(s): vendor

Goal: The vendor can view who is in their courses

Trigger: user heads to there profile and clicks courses and clicks view participants

Precondition: there are users enrolled into the course

Postcondition: user can see a list of participants

General Flow:

1. User goes to profile

2. Clicks on a course

3. Click view participants

Exceptions:

1. Cannot view participants: Display an error message (Unable to view participants) 

Tests:

1.1 Can I see a list of purchasers who are taking my course?

####__1.8 I want to be able to transfer files to the purchasers who are taking the course__
	
Use Case Name: TransferFile

Participant(s): vendor

Goal: The vendor can transfer files to purchasers in their courses

Trigger: user heads to there profile and clicks on course and clicks send file

Precondition: there is a part in the course webpage for the vendor that allows file transfers to course users

Postcondition: purchaser receives file

General Flow:

1. User goes to profile

2. Clicks course

3. Send File

4. Upload a file and send it

Exceptions:

1. Cannot send file: Display an error message (Unable to send file) 

Tests:

1.1 Can I send specific files such as pictures, pdfs, or videos to purchasers enrolled in my course.


###As A Purchaser:

####__2.0 I want to search for specific vendors__

Use Case Name: ViewVendors

Participant(s): purchaser

Goal: The purchaser can search for vendors based on category, tags, etc.

Trigger: Purchasers have a search button where they can press to open up a search prompt they can fill and then submit to return a list of courses

Precondition: there are vendors in the database that can be found on the website using the search

Postcondition: Purchaser sees the list of courses

General Flow:

1. User logs in

2. Clicks browse courses

3. Fill in search requirements then submits

4. List of courses displayed

Exceptions:

1. Cannot view courses: Display an error message (No courses found) 

Tests:

1.1 Was a list generated

1.2 Am I able to view other courses on the website?


####__2.1 I want to review and rank vendors based on my needs____

Use Case Name: ReviewVendors

Participant(s): purchaser

Goal: The purchaser can leave reviews on vendors for others to see

Trigger: Purchasers have a rating system they can fill out under a vendor page

Precondition: the generated list for the user can edit this list and rank the vendors

Postcondition: Purchaser can rate a vendor

General Flow:

1. User views vendor profile

2. User can leave review by filling out the rating form

3. Submits the review

4. Review is displayed

Exceptions:

1. Cannot view: Display an error message (No courses found) 

Tests:

1.1 Can I leave a rating?

1.2 Can other users leave a rating?

1.3 Can others see the rating I left?

####__2.2 I want to contact vendors regarding their services offered__

Use Case Name: ContactVendors

Participant(s): purchaser

Goal: The purchaser can contact vendors about details of a course

Trigger: Purchasers can press a button on the course page to send a message to the vendor for that course

Precondition: contact information on the user is available

Postcondition: Purchaser can leave a message or notification for a vendor

General Flow:

1. User views course detail page

2. User can press the contact vendor button

3. Leaves a notification for the vendor with or without a message by the purchaser

Exceptions:

1. Cannot send: Display an error message (Could not send notification to vendor) 

Tests:

1.1 Can I notify a vendor?

1.2 Can the vendor see who the notification is from?

####__2.3 I want to upload my own information for vendors to see__

Use Case Name: PurchaserInformation

Participant(s): purchaser

Goal: The purchaser can leave information about themselves for vendors to see

Trigger: Purchasers can edit their profile to add information about themselves

Precondition: users have a portion on their profile page that allows then to display information about themselve

Postcondition: Purchaser can upload information about themselves

General Flow:

1. User views profile

2. User can edit profile and add additional information

3. Information is displayed

Exceptions:

1. Cannot submit: Display an error message (Information not filled out) 

Tests:

1.1 Can a purchaser leave information?

1.2 Can other users view the information?


####__2.4 I want to print off a list of vendors and resort it to preference__
	
Use Case Name: PrintVendorList

Participant(s): purchaser

Goal: The purchaser can create a list of vendors, resort the list and print it.

Trigger: Purchasers wants to create a list of vendors of their choice.

Precondition: there are vendors in the database that can be viewed on the website

Postcondition: Purchaser printed a list of vendors

General Flow:

1. User goes to profile

2. Clicks on saved lists

3. Prints list

Exceptions:

1. Cannot find list: Display an error message (list unavailable) 

Tests:

1.1 Can a purchaser see their lists

1.2 Can they resort it

1.3 Can they print it

####__2.5 I want to save vendors of my choice to my profile__
	
Use Case Name: SaveVendor

Participant(s): purchaser

Goal: The purchaser can save vendors to their profile

Trigger: Purchasers wants to save a vendor

Precondition: there are vendors in that database and a purchaser can "bookmark" them to there profile

Postcondition: Purchaser can see the vendor saved in their profile

General Flow:

1. User goes to profile

2. Clicks on saved vendors

3. Views vendors

Exceptions:

1. Cannot save vendor: Display an error message (vendor cannot be saved) 

Tests:

1.1 Can a purchaser save a vendor?

1.2 Can a purchaser view their vendors saved?


###As an Admin:

####__3.0 I want to receive notifications__

Use Case Name: NotifyAdmin

Participant(s): Admin

Goal: The admin will be notified when there is vendor/purchaser activity or new accounts, etc.

Trigger: Admins will see a pop up on their profile and they can click it to see what notification it is

Precondition: there has been activity from the purchaser or vendor on the website that requires the admin to be notified

Postcondition: Admin will get notifications

General Flow:

1. Admin logs in

2. Admin sees a notification on their screen

3. Admin can click the notification to see what it is about

Exceptions:

1. Cannot view: Display an error message (No new notifications found) 

Tests:

1.1 Can an admin be notified about activities?

1.2 Can an admin receive multiple notifications?

1.3 Can an admin view details about that notification?


####__3.1 I want to be able to view all the informations of vendors and purchasers__

Use Case Name: ReviewInformation

Participant(s): admin

Goal: The admin can see all of the information between vendors and purchasers

Trigger: Admins can search for users and click on them to see further details about them

Precondition: there are vendors and purchasers in the system

Postcondition: Admin can search for information by accessing the database

General Flow:

1. Admin logs in

2. Admin can search for users by bringing up a list

3. Admin can click on a user to see further information

Exceptions:

1. Cannot find: Display an error message (No users found) 

Tests:

1.1 Can an admin bring up a list?

1.2 Can an admin click to view more information of an user?


####__3.2 I want to be able to approve purchasers before they gain access__

Use Case Name: ReviewPurchaser

Participant(s): admin

Goal: The admin can review and approve purchasers before they gain access to the site

Trigger: Admins are notified about new purchasers and can click to approve them or not

Precondition: there are purchasers waiting to be approved

Postcondition: Admin either approve purchaser accounts or not 

General Flow:

1. Admin logs in

2. Admin is notified about a new purchaser

3. Admin can approve or disapprove the purchaser

Exceptions:

1. Cannot find: Display an error message (No new purchasers found) 

Tests:

1.1 Can an admin be notified about a new purchaser?

1.2 Can an admin click to approve the purchaser?

1.3 Can a purchaser login in fully without being verified by an admin?

1.4 Can an admin click to disapprove the purchaser?


####__3.3 I want to be able to review and approve vendors__

Use Case Name: ReviewVendor

Participant(s): admin

Goal: The admin can review and approve vendors before they gain access to the site

Trigger: Admins are notified about new vendors and can click to view the form they submit to tell if they are legitimate or not and then can click to approve them or not

Precondition: there are vendors waiting to be approved

Postcondition: Admin either approve vendor accounts or not 

General Flow:

1. Admin logs in

2. Admin is notified about a new vendor

3. Admin can view details about the vendor 

4. Admin can approve or disapprove the vendor

Exceptions:

1. Cannot find: Display an error message (No new vendors found) 

Tests:

1.1 Can an admin be notified about a new vendor?

1.2 Can an admin click to approve the vendor?

1.3 Can a vendor login in fully without being verified by an admin?

1.4 Can an admin click to disapprove the vendor?

1.5 Can the vendor provide details to the admin about themselves?

1.6 Can an admin view the details about the vendor?


####__3.4 I want to manage vendor and purchaser by unique id generated when they register__

Use Case Name: ManageUsers

Participant(s): admin

Goal: The admin can manage users of the site

Trigger: Admins are able to access a list of users and then click on the user and be able to change any details they desire about a user

Precondition: there are users in the database

Postcondition: Admin are allowed to manage users 

General Flow:

1. Admin logs in

2. Admin accesses a list of users

3. Admin can then click on any user to change any details about them

Exceptions:

1. Cannot find users: Display an error message (No users found) 

Tests:

1.1 Can an admin open up a list of users?

1.2 Can an admin click on a user to access their details?

1.3 Can an admin change details of a user?


###As an Additional Resource:

####__4.0 I want to register for an account__

Use Case Name: AdditionalResourceAccount

Participant(s): Additional Resource

Goal: The additional resource user can login and out after making an account.

Trigger: user clicks login and creates an account or logins in if they already have an account.

Precondition: there is a webpage to allow for registration

Postcondition: An account is made and the user can upload links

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


####__4.1 I want to have my website linked on LearnEnergy website__

Use Case Name: LinkWebsites

Participant(s): Additional Resource

Goal: The additional resource user can link websites.

Trigger: After logging in they can click a button where they can post a link to a website

Precondition: there is a page on the the website for addition users

Postcondition: A website link is uploaded

General Flow:

1. Additional resource logs into their account

2. Additional resource clicks post link 

3. Provides the website and submits

Exceptions:

1. Cannot post link: Display an error message (Unable to post a link)

Tests:

1.1 See if the additional resource can post a link

1.2 See if the link shows up under course listing searches


####__4.2 I want to be able to communicate with purchasers requiring assistance or information from my site__

Use Case Name: CommunicateWithPurchasers

Participant(s): Additional Resource

Goal: The additional resource user can communicate with users who want to access their site.

Trigger: Purchasers are asking for assistance or information

Precondition: there is contact information available on the users profile

Postcondition: Additional resource can communicate in some form with the user

General Flow:

1. Additional resource logs into their account

2. Additional resource can send messages to users 

Exceptions:

1. Cannot message: Display an error message (Unable to message the user)

Tests:

1.1 See if the additional resource message a user


# Sprint 2 Additions:

## Prioritization of the System Features:

Here we will look into doing these website system features in the following order, we may working on several features in parallel depending on how we can get things done or if the user stories are related to each other enough.

__1. User (Vendor, Purchaser, Admin, Additional Resource):__

-> Sign up, authentications by admin, login, logout

-> User Stories: 1.0

__2. Vendor:__

-> User Stories: 1.1, 1.2, 1.3, 1.5, 1.6, 1.7, 1.8

__3. Purchaser:__

-> Edit own profile

-> search courses 

-> Bookmark courses/vendors

-> Generate search list

-> User Stories: 2.0, 2.1, 2.3, 2.4, 2.5

__4. Purchaser:__

-> Send EI and RFP, contacts

-> Accept EI and RFP

__5. Admin__

-> Receive notifications

-> View Vendor/Purchaser Information

-> User Stories: 3.0, 3.1, 3.2, 3.3, 3.4

__6. Vendor__

-> Extra marketing feature (ie. videos, feature articles)

-> User Stories: 1.4

__7. Additional Resource:__

-> User Stories: 4.0, 4.1, 4.2

## MVP

Our MVP would consist of 3 of the 4 users (Admin, Vendor, Purchaser) with the 4th being added on if time permits (additional resource). In terms of system features we would want:
- The Admin to be able to accept/decline new users, receive notifications on vendor/purchaser activity.
- The Vendor to be able to create/edit courses; ability to add at least images to the the courses.
- The Purchaser to be able to search for vendors/courses; sign up for courses.
- The EOI and RFP would be a key feature to have in the MVP; where the purchaser can send EOIs and RFPs to specific vendors about custom training.
- Each user would have their own kind of profile page
- New users are able to sign up for the site by filling out information fields


