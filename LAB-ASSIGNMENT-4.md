**Name: Jyoshi Harish Chandra,Class ID- 09,Team 8-2**

**Technical partner Details:**

**Name: Sai Nagarjuna Kolla,Class ID- 12,Team 8-2**

**Contribution:**

Jyoshi Harish Chandra: Webservice 1(Clarifai API),Karma and Jasmine Test Cases and UI(50%),

Sai Nagarjuna Kolla: Webservice(Uclassify API),Login and register pages,YSlow.(50%)

**Plugins used :**
1.Clarifai plugin
2.Camera Plugin
3.Firebase plugin

For this Lab Assignment we created an ionic application which have below features.

## ****A. Login/Registration using Firebase Authentication.****

1.Created an ionic application with blank template.

2.Created a login and register page with email and password as the inputs.

3.Created a project in the Firebase and authenticate with the login and register page created in ionic.

4.User can register with the email and password that will be stored in the firebase cloud.

5.After registering, the user can login with the email and password created and navigate to the Home Screen

**Login page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/login.jpeg)

**Login page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/login%20page.jpeg)

**Firebase Authentication**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/firebase%20authentication.png)


## ****B. Web service 1 using Clarifai API****

1.This web service is used to visualize the images requested to API.

2.User can uplaod a image using the camera in the mobile.

3.Once image is uploaded, we can see the image on the home screen

4.We can get the prediction of the image by requesting the base64 format of the image to the Clarifai Rest API

5.Once the request has made, the API returns top 10 results in the form of JSON

**Code snipppet of Clarifai API**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/clarifai%20API.png)

**Home Page**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/home%20page.jpeg)

**Camera Access**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/camera%20access.jpeg)

**Image upload alert**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/alert.jpeg)

**Image uploaded**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/image%20uploaded.jpeg)

**Clarifai Prediction**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/visual%20recognition.jpeg)


## ****C.Web service 2 using Uclasssify API****

1.This web service is used to get the sentiment analysis.

2.User enters the text in the text field and clicks on the analyze button.

3.Once the request is made, the API returns the postive and negative percentage of the text entered.

**Code snippet of Uclassify API**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/Uclassify.png)

**Results when various inputs are entered**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/sentimental%20analysis.jpeg)
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/sentimental%20analysis%202.jpeg)
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/sentimental%20analysis%201.jpeg)

## ****D.Plugins Used:****

**1.Clarifai plugin is installed via npm using **npm install clarifai** command**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/clarifai%20plugin.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/Clarifai%20plugin%20(2).png)

**2.Camera Plugin is used in this assignment which we are going to use in our project**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/camera%20pligin.png)

**3. Firebase plugin is used in this assignment which we are going to use in our project**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/firebase%20authentication.png)

## ****E.Karma and Jasmine Unit test cases****

1.We have written 3 unit test cases for the login page using karma and jasmine framework.

2.Navigate to the Ionic project and go to the node_modules folder.

3.Install the karma and jasmine modules.
 
4.Now create karma.conf JS file using.
 
5.Add the files of source and test cases into the karma config file.

6.Now create three test cases in angular js file.

7.We have created test cases for username and password to check if the username is empty, password is empty and both username , password is empty.

8.Test cases are executed through the karma.conf.js file and results are executed in the console.

**karma.config page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/karma%20cofig.png)

**Test cases js page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/test%20cse.png)

**Execution of test cases**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/karma%20init.png)

## ****F.Performance Testing using YSlow****

1.Installed the YSlow extension for chrome browser and started the application.

2.We can see the results, grades and statistics of the application from the Yslow.

**Graded C in Login page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/yslow%20login%20page.png)

**Login page statistical report**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/yslow%20login%20statistics.png)

**Graded C in home page**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/yslow%20homepage.png)

**Home page statistical report**
![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/yslow%20home%20page%20statsistics.png)

## ****G. Application Deployment****

1.The application is deployed and tested on both Web application and Android application

**Screenshots of application in mobile**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/login%20page.jpeg)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/home%20page.jpeg)

**Screenshots of application in web**

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/login%20page%20in%20web.png)

![](https://github.com/CS5551-team8-2-LabAssignments/Lab-assignment-4/blob/master/Documentation/home%20page%20in%20website.png)




