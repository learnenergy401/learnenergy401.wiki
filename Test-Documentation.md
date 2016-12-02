#How to test:

- go into firefox and run the selenium extension (https://addons.mozilla.org/en-US/firefox/addon/selenium-ide/)
- you can find our selenium tests in Selenium_Tests folder
- run the selenium tests at a medium speed

---
    --> use test_login to log into the test account
    --> use test_logout to log out of the test account

---
    --> use test_ad_signup to sign up an additional user
    --> use test_purchaser_signup to sign up a purchaser
    --> use test_vendor_signup to sign up a vendor

---
    --> use test_admin_login to log into the admin account
    --> use test_view_candidates to view the potential candidates

---
    --> use test_course_viewsearch to view the search portion of the website
    --> use test_ad_view to view the portion of the website that shows additional users
    --> use test_view_vendor to view vendors on the website

---
    --> use test_purchaser_login to login into the test purchaser account
    --> use test_vendor_login to login into the test vendor account
    (admin should approves these accounts if they have not done so already)

---
    --> use test_purchaser_updateprofile to update the profile of the test purchaser account
    - (should be logged into the purchaser account before running test)
    --> use test_vendor_updateprofile to update the profile of the test vendor account
    - (should be logged into the vendor account before running test)
---
    --> use test_submitrfp to create a test rfp form
    - (should be logged into the purchaser account before running test)
    --> use test_purchaser_vieweoirfp to view any eois or rfps available
    - (should be logged into the purchaser account before running test)
    --> use test_vendor_addcourse to add a test course
    - (should be logged into a vendor account before running)
---
    --> use test_submiteoi to create a test eoi form
    - (should be logged into the purchaser account before running test, and test_vendor_addcourse was previously run)