## Functional requirements
* Registration – the user should be able to fill in the required information and be added into the database.
* Login – after successfully registering, the user should be able to login as a general user or a moderator.
* Manage profile – the user should be able to change their personal information such as username or profile picture.
* Ask/answer – the user should be able to ask and answer questions.
* Comment/vote – the user should be able to comment and vote on questions and answers.
* Mark answers as correct – the user asking the question should be able to mark answers to their question as correct.
* Moderate – the moderators should be able to moderate questions and answers.
* Achievements – the user should be able to earn achievements for participating in the forum.
* Logout – the user should be able to successfully log out once they are done.

## Non-functional requirements
* The system should be user-friendly, simple, and easy to understand.
* The system should be secure.
* The system should be reliable, no bugs, crashing, etc.
* The system should work smoothly and not be affected when the number of users increase.

## Use Cases
* Login/Register
* Ask/answer questions
* Filter using search bar/tags
* Vote on questions and answers
* Mark answers as correct (User asking question)
* Moderate questions and answers (Moderator)
* Earn achievements for participating in the forum
* Edit personal details: Display Name, Full Name, Phone Number, Password, Display Picture
* Delete Account
* Logout

## User Stories with Acceptance Criteria and Tasks Sprint 1
### Homepage
* As a user, I can view the latest and top questions available on my homepage, to get a deeper understanding of a topic and see what’s popular.
    * Given I am a user when I open the website then I can view the latest and top questions available on my homepage, to get a deeper understanding of a topic and see what’s popular.
* As a signed in user, I can sign out, to return back to the login screen or homepage.
    * Given I am a registered user, when I successfully sign in and complete my session then I can logout to return to the login screen or homepage.
* Tasks: design home screen, add navigation bar to get to other pages, ensure that users are directed to correct pages.

### Registration page
* As a new unregistered user, I can successfully register, as a moderator or general user, with an email, username, and password to use the features provided by Wits Overflow.
    * Given I am a new unregistered user, when I enter a unique email, username, and password, then the system will add me to the database as a successfully registered user.
* Tasks: design registration screen, ensure correct error messages are displayed should the invalid information be entered.

### Login page
* As a registered user I can successfully login with my username and password to use the features provided by Wits Overflow.
    * Given I am a registered user and have the correct username and password when I fill in my username and password then I should be able to access Wits Overflow.
* Tasks: design login screen, code login, ensure correct error messages are displayed.

### Account page
* As a registered user, I can update my password and click the “Save changes” button, in order to change my password.
    * Given that the user is signed in and on the account page, when the user edits their password and clicks the “Save changes” button, then their password should be updated.
* As a registered user, I can delete my account in order to remove my account from the Wits Overflow database.
    * Given that the user is signed in and on the account page, when the user clicks the “Delete Account” button, then their account should be deleted from the Wits Overflow database.
* As a registered user, I can view my question history to see all the questions I have posted.
    * Given I am a registered user, when I successfully login and navigate to the account page, then I can see my question history to see all the questions I have posted.
* Tasks: Design Account screen

### Ask a question page
* As a registered user I can navigate to the question page by clicking the “add question” button and type my question but cannot post it yet.
    * Given that I am a registered user, when I navigate to the question page and click the “add question” button then I am able to type my question but cannot post it yet.
* Tasks: add button to the home page, design the questions page layout 

## User Stories with Acceptance Criteria and Tasks Sprint 2
### Registration
* As a new user, I can enter my information and click "Sign up" to become a registered user and access more features of the website.
    * Given I am a new user, when I enter my information and click "Sign up", then I can access more features of the website.
* Tasks: Code registration with validation

### Homepage - view latest and top questions
* As a user, I can view the latest and top questions available on my homepage, to get a deeper understanding of a topic and see what’s popular.
    * Given I am a user when I open the website then I can view the latest and top questions available on my homepage, to get a deeper understanding of a topic and see what’s popular.
* Tasks: Code to display latest and top questions

### Ask a question
* As a registered user I can navigate to the question page by clicking the “add question” button, type my question and post it to the website.
    * Given that I am a registered user, when I navigate to the question page and click the “add question” button then I am able to type my question and post it to the website.
* Tasks: Code to ask a question 

### Tags
* As a registered user, I can use the search bar or click on a "tag" that will filter the questions to provide me with only what I am looking for.
    * Given I am a registered user, when I use the search bar or click on a tag, then the questions will be filtered and I will be provided with only the information I am looking for.
* Tasks: Code search bar and tags to allow filtering of questions.

### Vote on answers
* As a registered user, I can upvote or downvote an answer to let other users know if I found the answer helpful.
    * Given I am a registered user, when I successfully login and navigate to an answer then I can upvote or downvote an answer to let other users know if I found the answer helpful.
* Tasks: code upvote and downvote answers.

## User Stories with Acceptance Criteria and Tasks Sprint 3

### View questions
* As a registered user, I can view all the questions asked to see what help other users need.
    * Given I am a registered user, when I successfully login and navigate to the "View All" page, then I can see all the questions asked by other users.
* Tasks: Add correct navigation buttons, design and code "View All" page

### Answer questions
* As a registered user, I can answer questions to help other users.
    * Given I am a registered user, when I successfully login and navigate to the "View All" page, then I can see all the questions asked by other users and respond to the questions.
* Tasks: Code and design page to answer questions

### Update password
* As a registered user, I can update my password and click the “Save changes” button, in order to change my password.
    * Given that the user is signed in and on the account page, when the user edits their password and clicks the “Save changes” button, then their password should be updated.
* Tasks: User's information is pulled from database and displayed correctly, code to update password 

### View question history
* As a registered user, I can view my question history to see all the questions I have posted.
    * Given I am a registered user, when I successfully login and navigate to the account page, then I can see my question history to see all the questions I have posted.
* Tasks: Code to view the user's question history

### Vote on questions
* As a registered user, I can upvote or downvote an question to show my opinion.
    * Given I am a registered user, when I successfully login and navigate to a question then I can upvote or downvote the question.
* Tasks: code upvote and downvote questions.

## User Stories with Acceptance Criteria and Tasks Sprint 4

### Achieve badges
* As a registered user, I can achieve badges on answers.
    * Given I am a registered user, when I successfully login and answer questions, then I can achieve badges on my answers.
* Tasks: Add achievement badges.

### Moderate questions
* As a registered user, I can moderate questions to ensure questions stay relevant and appropriate.
    * Given I am a registered user, when I successfully sign up as a moderator and login, then I can see all the questions asked by other users and moderate them.
* Tasks: Check if users' are registered as a moderator, and then add a Delete button to the Question List page for moderators.

### Moderate answers
* As a registered user, I can moderate answers to ensure answers stay relevant and appropriate.
    * Given that the user is signed in as a moderator, when another user answers a question, then they can moderate answers.
* Tasks: Check if users' are registered as a moderator, and then add a Delete button next to users' answers for moderators. 

### Comments
* As a registered user, I can comment on answers that are posted by other users.
    * Given I am a registered user, when I successfully login and navigate to people's answers, then I can comment my opinions on their answers.
* Tasks: Add a comment section for every question that users answer.

