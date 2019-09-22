# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 12 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP was focused on how Angular works, such as creating components, dealing with NgModules, and event and two-way data binding.

# Objectives
## Task 1
***To-Do Application***: Develop a basic to-do list application using Angular (not AngularJS) elements. 

## Task 2
***Calculator***: Develop a basic calculator application using Angular (not AngularJS) elements.
# Implementation
- I created the project using these commands:
 ```sh
$ npm install -g @angular/cli
$ ng new ToDoList
$ ng new Calculator
$ npm install bootstrap --save
 ```
- Then I installed bootstrap:
 ```sh
$ npm install bootstrap --save
$ npm install jquery popper.js --save
 ```
- Finally, I added them to the ***angular.json*** file.
 ```sh
 "styles": [
              "node_modules/bootstrap/dist/css/bootstrap.min.css",
              "src/styles.scss"
            ],
            "scripts": [
              "node_modules/jquery/dist/jquery.min.js",
              "node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]
 ```

## Task 1
### This is how it looks before adding items.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/ICP5/Documentation/Task1-1.JPG)
### After adding three items, this how it looks like.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/ICP5/Documentation/Task1-2.JPG)
### After removing the second item from the list, it looks like this.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/ICP5/Documentation/Task1-3.JPG)
## Task 2
### This is how it looks before doing the operation.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/ICP5/Documentation/Task2-1.JPG)
### showing the result of the operation.
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/ICP5/Documentation/Task2-2.JPG)



# Conclusion
That concludes my implementation for ICP 5.  I successfully met all the requirements, and I will continue to learn more about Angular and TypeScript.
