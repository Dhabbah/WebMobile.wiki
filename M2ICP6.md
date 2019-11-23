# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 12 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP was focused on how to use Text-to-Speech and Speech-to-Text.

# Tasks

Create a Medical Assistant Application in the following steps

1.	Use the layout given in second use case speech to text.
2.	As soon as the app opens it should say hello
3.	Then the user clicks on the mic button to say hello
4.	Once the user said hello the app should speak “what is your name”
5.	Then the user clicks on the mic button to say, “My name is” +<your name>
6.	Extract the name of the user and then save it as editor level.

```sh
private SharedPreferences preferences;
private SharedPreferences.Editor editor;
preferences = getSharedPreferences(PREFS,0);
editor = preferences.edit();
editor.putString(NAME,<extracted name>).apply();//private static final String NAME = "name";
```
7.	Also show the name on screen 
8.	When the user asks the following questions, appropriate answers should be given: 

| Question| Answer |
| :------: | :------: |
| I am not feeling good. What should I do? | I can understand. Please tell your symptoms in short |
| Thank you, my Medical Assistant | Thank you too + <user name> + Take care |
| What time is it? | The time is + <current time> |
| What medicines should I take? | I think you have a fever. Please take this medicine. |

## Hint: (Java code to get time)
```sh
SimpleDateFormat sdfDate = new SimpleDateFormat("HH:mm");//dd/MM/yyyy
Date now = new Date();
String[] strDate = sdfDate.format(now).split(":");
if(strDate[1].contains("00"))
    strDate[1] = "o'clock";
system.out.println("The time is " + sdfDate.format(now));
```

# Implementation

Once the app opens, it is going to speak up saying, "Hello, what is your name?"

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/1.jpg)

**Part 1:** the user will say his/ her name.

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/2.jpg)

**Output**

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/3.jpg)

**Part 2:** the user will say what time is it

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/i2.jpg)

**Output**

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/o2.jpg)

**Part 3:** I'm not feeling good what should I do

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/i3.jpg)

**Output**

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/o3.jpg)

**Part 4:** What medicine should I take

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/i4.jpg)

**Output**

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/o4.jpg)

**Part 5:** thank you

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/i5.jpg)

**Output**

![image1](https://github.com/Dhabbah/WebMobile/blob/master/M2ICP6/Documentation/o5.jpg)


# Conclusion
That concludes my implementation for ICP 6 in Module 2.  I successfully met all the requirements, and I will continue to learn about Android application development.