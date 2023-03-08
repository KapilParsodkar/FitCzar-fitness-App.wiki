Requirements for this project are presented in the form of user stories, each specifying an action toward a result from the point of view of a system actor.  The standard Agile development format for a user story is:

**“As <_actor_>, I want to <_action_> so that <_result_>.”**

This actor can be a human user, or one of the system components.

### Considerations for the Web App
* The registration process should be simple and straightforward, with fields for email, password, and username.
* The app should validate user input and display appropriate error messages if required.
* Upon successful registration, the user should be redirected to the login page.
* The login page should have fields for email and password.
* The app should validate the user’s login credentials and display appropriate error messages if required.
* Upon successful login, the user should be redirected to the app’s home page.
* The app should provide the option to remember the user’s login credentials for future logins.
* The app should provide the option to reset the user’s password if they forget it.
* The app should maintain the user’s session until they explicitly log out.

## 1) User Requirements
101.	As a potential user, I want to register and create a profile so that I can track my progress and access personalized recommendations.
102.	As a user, I want to set fitness goals (e.g. weight loss, muscle building, endurance training) and track my progress so that I can see how I’m doing and adjust my activities as needed.
103.	As a user, I want to access a library of exercises with detailed instructions and animations so I can learn proper form and technique.
104.	As a user, I want to track my daily activity (e.g. steps, calories burned, distance traveled) so that I can monitor my progress and make adjustments as needed.
105.	As a user, I want to access personalized meal plans and track my nutrition so that I can monitor my diet and make adjustments as needed.
106.	As a user, I want to update my biometric profile so that the app will account for changes in my personal situation.
107.	As a user, I want to be notified if my recorded activities appear to be risky or unproductive so that I can protect my health.
108.	As a user, I want to reset my account password so that I can continue using the service if I forget the previous password.
109.	As a user, I want to change my account e-mail so that I can use my account with a new address.
110.	As a user, I want to identify equipment, spaces, and activities that I have access to and am willing to use so that the app supports activities that fit my circumstances.
111.	As a user, I want to identify my physical needs and impediments to the app so that it doesn’t recommend activities I can’t or won’t do.

## 2) Front-End Requirements
201.	As the FitCzar web app, I want to relay user registration data to the back-end program so that a new user can create an account.
202.	As the FitCzar web app, I want to relay user login data to the back-end program so that it will grant an existing user access to their account.
203.	As the FitCzar web app, I want to display the reason for failed access attempts to the user so that they’ll know to try again.
204.	As the FitCzar web app, I want to grant the user access to their account once the back-end program approves it so that they’re able to use its features.
205.	As the FitCzar web app, I want to obtain biometric data from new users so that the back-end program can use it to make better recommendations.
206.	As the FitCzar web app, I want to obtain specific goals and needs from the user so that the back-end program can use them to make recommendations and track progress.
207.	As the FitCzar web app, I want to present exercise routines requested by the user so that they can do them correctly.
208.	As the FitCzar web app, I want to get activity reports and profile changes from the user so that the back-end program can factor them into its recommendations.
209.	As the FitCzar web app, I want to present activity recommendations from the back-end program so that the user can achieve better results.
210.	As the FitCzar web app, I want to present observations on progress or lack of progress from the back-end program in an encouraging way so that the user will be motivated to succeed.
211.	As the FitCzar web app, I want to encourage the user to list any equipment, facilities, spaces, or activities they have access to and are willing to use so that the back-end program can take them into account in its recommendations.
212.	As the FitCzar web app, I want to enable the user to list any physical needs or impediments so that the back-end program can take them into account in its recommendations.  {This can include health conditions, and also such things as lack of access to the safe spaces, equipment, or support necessary for certain activities.}

## 3) Back-End Requirements
301.	As the FitCzar back-end program, I want to authenticate login requests from the web app so that I grant access only to registered users.
302.	As the FitCzar back-end program, I want to register accounts for validated new users so that they can begin using the service.
303.	As the FitCzar back-end program, I want to reject new-user requests that have the same registration ID as existing accounts so that existing accounts are protected.
304.	As the FitCzar back-end program, I want to receive biometric data for the user so that I can optimize and personalize recommendations.
305.	As the FitCzar back-end program, I want to receive activity reports from the user so that I can optimize and personalize recommendations.
306.	As the FitCzar back-end program, I want to make recommendations to the user based on their goals, activity reports, and biometric details so that they can achieve the best results.
307.	As the FitCzar back-end program, I want to send notifications to the user if their profile or activities indicate a health risk so that they can make changes for their own safety.
308.	As the FitCzar back-end program, I want to maintain all user data in a secure, reliable database so that I can provide service to users on demand.
309.	As the FitCzar back-end program, I want to send praise to the user for any progress or completed activity toward goals so that the user will remain motivated.
310.	As the FitCzar back-end program, I want to send encouragement to the user for any lack of progress or lack of activity toward goals so that the user will be motivated to keep trying.
311.	As the FitCzar back-end program, I want to maintain a record of any equipment, facilities, spaces, or activities the user has access to and is willing to use so that I can tailor recommendations to their circumstances.
312.	As the FitCzar back-end program, I want to maintain a record of any impediments reported by the user so that I can avoid making recommendations the user can’t or won’t follow.
