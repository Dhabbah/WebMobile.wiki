# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 12 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP was focused on how to develop an android application using the android studio. 

# Objectives 
## Task
- Create a simple login application with the following requirements:
1. The main activity should look as shown [here](https://umkc.app.box.com/s/2qipnndme5iiad24lw7kjoo68wvu92ib).
2. Create the "Login" button, the screen should navigate to welcome screen if the login credentials are valid otherwise app should display an appropriate message to the user.
3. Create the "Logout" button on the welcome screen.
4. When clicking on the "Logout" button, the screen should navigate to login screen.

# Implementation

First, I enabled the internet permission in AndroidManifest.xml using the below line:
```sh
 <uses-permission android:name="android.permission.INTERNET"/>
```
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP1/Documentation/4.PNG)

Then I have created two activities. One is for the login screen, and the other one is for the welcome screen.

### Here is the activity for login
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP1/Documentation/1.PNG)

### Here is how it looks if the username or the password is wrong.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP1/Documentation/2.PNG)

### After you log in successfully, it is going to navigate to the welcome screen as below.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP1/Documentation/3.PNG)


# Conclusion
That concludes my implementation for ICP 1 in Module 2.  I successfully met all the requirements, and I will continue to learn about Android application development.