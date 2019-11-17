# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 12 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP was focused on how to use SQLite, History, Data Types, CRUD operations, Address Book, Firebase authentication and Database.

# Tasks
This ICP has two projects using: **SQLite** and **Firebase**.
## SQLite
1- Open the use case SQLite provided in the source code and understand how the control flows from the source 
code to UI.

2- Add the following functionality to the app:
- Updating employee details.
- deleting employee or employer details.


## Firebase
1- Open the use case ‘Firebase’ provided in source code and understand how the control flows from the source 
code to UI.

2- Add **ANY ONE OF THE** following functionalities to the app:
- Log out.
- Delete feature.



# Implementation

## SQLite
**Updating the data**

First, I added some data for an employee and displayed it by clicking on the search button:

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task1-1.PNG)

Second, to update the data, I wrote a function that will allow us to update the data by using the employee's name. In this example, I updated the last name.

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task1-2.PNG)

**Deleting the data**

By writing the first name and the last name of the employee, his data will be removed once clicking on the delete button.

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task1-3.PNG)

## Firebase
**Saving information**

First, here is how it looks after sign in successfully. 

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task2-1.PNG)

Once we add the name and phone number then clicking on the save button, it will add the information to the Realtime Database. Then we can update it.

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task2-2.PNG)

**Log out** 

The main task here is to use the sign out function to logout from firebase.

Here is how we do it.
```sh
FirebaseAuth mAuth = FirebaseAuth.getInstance();
mAuth.signOut();
```
In this project, I created a new button and write this method.
```sh
        btnsignout.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                FirebaseAuth mAuth = FirebaseAuth.getInstance();
                try {
                    mAuth.signOut();
                    startActivity(new Intent(HomeActivity.this, LoginActivity.class));
                }catch (Exception e) {
                    Log.e(TAG, "onClick: Exception "+e.getMessage(),e );
                }
            }
        });
```

Once the logout is successful, it will go to the login activity.

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP5/Documentation/Task2-3.PNG)

# Conclusion
That concludes my implementation for ICP 5 in Module 2.  I successfully met all the requirements, and I will continue to learn about Android application development.