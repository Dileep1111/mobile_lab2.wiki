
# WEB-MOBILE-COMPUTING
# LAB ASSIGNMENT-3


###                                                     By,

### 							Dileep Kumar Durgam(8)

### 							Herbert(31)

### 							Lab ID: 8





Youtube Link1: https://youtu.be/HAqLwwIbkY0


Youtube Link2: https://youtu.be/_dxIRPqt5ng



GIthub Link: https://github.com/Dileep1111/mobile_lab2/tree/master/Source




Overview:
We have two use cases .
1)Using twitter API to get the friends list of the searched person.

This part is for using twitter api and find friends list and show them in a tree visualization using d3.js

![fig1](https://github.com/Dileep1111/mobile_lab2/blob/master/Source/ScreenShots/Twitter/lab22.png?raw=true)

![fig2](https://github.com/Dileep1111/mobile_lab2/blob/master/Source/ScreenShots/Twitter/lab22.png?raw=true)

![fig3](https://github.com/Dileep1111/mobile_lab2/blob/master/Source/ScreenShots/Twitter/lab2ii.png?raw=true)


We got the twitter API from the developers.twitter . we get Consumer_key, Consumer_secret, access_token, access_token_secret. Then we saved the twitter data into a json format which we use it here.
We used d3.js  to visualization of the tree of friends of the twitter data.


### Task2:

Create a mobile application with the following requirements. The application should have good UI/UX.
Include features such as login, signup, and social login
After login, the application should display a welcome message with user details
(e.g., username, gender, 
university, branch, profile image etc.). No limit on user details, you can use your creativity on this screen.
It should have logout button

The Home Page of the  Mobile Application is,
created a login Xml file.
![fig4](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/xml1.JPG)

![fig5](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/code2.JPG)

![fig6](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/app1.JPG)

![fig7](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/app2.JPG)

![fig8](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/App3.JPG)

![fig9](https://github.com/praveenpoluri/web-technologies/raw/master/source/mobilelab1/App5.JPG)

Then we registerd for call back by creating a callbackManager to handle login responses by calling ‘CallbackManager.Factory.create’.

Finally we have to check the login status.

Google Sign In in the  Application.

First we included the google maven repository, then we have to configure a google API Console Project.
After Configuring the API console we have to Configure Google Sign In and Google SigninClient object.  
Next we done Checking for an existing signed-in user  and Adding the Google Sign-in button to your app
