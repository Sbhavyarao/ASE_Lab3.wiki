# Objective:
Create a web application using HTML, CSS, Angular and Bootstrap.
1.Created Login ,Registration ,Home pages using localstorage.
2.Used Nutritionix and text to speech converter APIs.
# Features:
* User can register using register page. Added form validations and alert messages. 
* User can login once he/she enters the valid details.If not error messages were shown.
* User can see the calories and weight for the food searched.
* Text to speech API will readout the searched item name once the user clicks search button.
# Implementation:
1)	Created an angular project in WebStorm IDE. By default, “app” component will be created. Also created 3 components home, register, login.

 ![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/1.PNG)


2) Created input tags and added form validations with corresponding messages.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/2.PNG)


3)	Used local storage to store the user details.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/3.PNG)

4)	Used the same local storage to retrieve the user data while logging.If the credentials are wrong we are displaying an alert message(used sweet alert 2).

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/4.PNG)


5)	Used nutritionIx API to get the nutrition data. For that we created a service and did a http get call.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/5.PNG)

6)	Used responsiveVoice API to convert the text searched to speech.Created keys in https://responsivevoice.org/api/ .

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/6.PNG)

7)	Implemented Routing using AppRoutingModule.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/7.PNG)

# Design:


1)	By default login page will be shown to the user.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/8.PNG)

2)	If the user doesn’t have any account he can register using register link which will navigate to the registration page.


![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/9.PNG)

3)	Added form validation to display errors.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/10.PNG)


4)	Added success message using sweet alert.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/12.PNG)

5)	Used local storage to store the user data.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/11.PNG)


![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/13.PNG)


6)	Once the user logins with home page is shown. If not displayed error messages.

![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/14.PNG)


![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/cap.PNG)

7)	User can view the searched item nutrition data like calories, weight in grams.And Searched keyword is also announced


![](https://github.com/Sbhavyarao/ASE_Lab3/blob/master/images/15.PNG)




# References:
*	https://www.w3schools.com/
*	https://developer.nutritionix.com/login
*	https://responsivevoice.org
*	https://sweetalert2.github.io/#examples
*	https://angular.io/guide/form-validation
*	https://getbootstrap.com/docs/4.0/getting-started/introduction/


# Conclusion:
* Got an idea about routing in angular, local storage concepts.

















