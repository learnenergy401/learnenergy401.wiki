#LearnEnergy Marketplace: Future Developers & Administrators
---

##To get our system: 
* Our github repository: https://github.com/learnenergy401/learnenergy401
* To run our website, after you pull from the repository, open your terminal and change your directory until you are in the learnenergy folder. Then do npm install then npm start on the terminal
* After the command npm start, a user can access the website on their local machine at http://127.0.0.1:8100/
* Our site is also deployed and can be accessed at https://learn-energy-ea26f.firebaseapp.com/#/ 

---

##Account Information: 
* There is a premade admin account since the website does not have a way to create another admin account
    * Email: admin@gmail.com
    * Password: password
* To access firebase: https://console.firebase.google.com/ 
    * Email: team401ggop@gmail.com
    * Password: thisispassword
* To access the youtube account which hosts the frontpage video:
    * Email: learnenergy401@gmail.com
    * Password: learnenergy1

---

##System Layout: 
The LearnEnergy website was developed using react js for frontend and firebase for backend. React redux was a major library that we also used along with material design lite (MDL) by google for css. For navigation, we use react router. React js works in a way that each file is represented as a class which contains DOM elements as well as functions. This way, we can have each class as a page on our website.   

To add new pages to navigate through the website, users will have to make changes to our Router file which contains information about navigation on the site. React router works by first importing classes from other files and then it is able to route paths. Each path is based off different components that we import from our classes. 

In order to access our database there is an actions folder in our project contains files that contain multiple function calls that will connect to our firebase database and do actions based off the function. In a sense, it is our way of reaching for our backend and to keep the front end from directly being able to manipulate data in our database. This files’ function calls works as our getter and setter. With this structure our project only includes one-way data flow that asynchronicity issue is avoided.

The actions’ function calls will also dispatch cases to our reducers. Our reducers act in a way so that they contain information to either store into the database or fetched from the database. This information is kept in states, and transferred by payload from redux. These states are constantly changing as a user goes through different pages. Each page will fetch from the database the information that they need and it will be stored in states. 

---

##Helpful Documentation: 
* React js Documentation: https://facebook.github.io/react/docs/hello-world.html 
* Firebase Documentation: https://firebase.google.com/docs/
* Redux Documentation: http://redux.js.org/
* Material Design Lite Documentation: https://getmdl.io/ 
* React Router Documentation: https://github.com/ReactTraining/react-router 
* Es Docs: https://learnenergy401.github.io/learnenergy401/ for documentation about our websites’ functions 

---

##For future plans: 
Some of the features that we wanted to include but did not have enough time for:
* Having sub accounts under company accounts
* Being able to purchase a course and download relative content
* Being able to print off the list of all bookmarked vendors
* Redo Expression of Interest forms to be correct
    * Able to send to multiple vendors
    * Editable
    * Located in vendor list
* Include pdf/video at the end of the Request for Proposal form
* Make forms more organized (tabs)
* Include more details in course
    * Should add links to pdf (detail of the course) for each course
    * Should have photos for each course
* Include more details in additional resources
    * Add description to additional resources
    * Be able to search additional resources
