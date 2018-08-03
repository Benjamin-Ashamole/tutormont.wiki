Welcome to the tutormont wiki!

# HermesTutor
This is a web application that will allow college students signup to tutor themselves. It is a way to connect students who need tutoring, to those who can tutor them. 
​
## Audience
Students in college who need tutoring or want to tutor to make a little extra money.
​
## Experience
A user opens the web app, and can sign up to be a tutor, but can also be tutored.
After signing up, He/She searches for a tutor, either by name (e.g 'Robert Loggia') or by class
(e.g 'Chem 101'), and the web app returns a list of tutors based on the search and the user can contact the tutor through chat or e-mail.
​
# Technical
## Models
USER Model: User model will have first, last, school, username, password, email, tutor (t/f), classes (an array to hold all the classes the tutor can teach). 
Review Model: The review model will have a body. 
Tutor Model:
​
## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
Landing Page (index.hbs), Signup page (users/new.hbs), Login page (login.hbs), Tutors index (tutors/index.hbs), Tutors show (tutors/show.hbs), Reviews index (review/index.hbs), Add Review (review/new.hbs). 

![login.hbs](login.jpg)
## Routes
[What routes will we need? What will they do?]
Landing page (index.js), tutors.js (show, index, new, create, update, edit, delete?), users.js (Index, new, create, delete?), reviews.js (index, new, create, edit, update delete)
​
​
## Other
[Any other frameworks / things we will need? Helpers? Services?]
Hopefully 1 or 2 Api's to help me sort people into schools and classes. Bootstrap and possibly Jquery.
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Day 1 Allow User to sign up, login and edit user data
- Day 2 Allow User to sign up, login and edit user data
- Day 3 Allow User to search for a tutor by name and class
- Day 4 Allow User to search for a tutor by name and class
- Day 5 Allow User to search for a tutor by name and class
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Day 6 Implement chat between the user and tutor
- Day 7 Implement chat between the user and tutor
- Day 8 Implement chat between the user and tutor | Let user post review on tutor
- Day 9 Let user post review on tutor
- Day 10 Let user post review on tutor

​
## Week 6 - Polish
[List of tasks needed to polish and launch on a live server]
- Day 11Make the site look Nicer 
- Day 12 Make sure all functions are working properly

