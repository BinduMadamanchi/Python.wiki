# **Python Lab1 Report**

## **Team Members :**

### Member 1 :  Naga Bindu Madamanchi (21)
### Member 2 :  Rishitha Chowdary Bobba (3)

## **Instructor :**  Saria Goudarzvand 

## **Aim** : To get complete Knowledge and hands on experience on Basic concepts of Python.

## **Objective:** To complete the tasks given using the python concepts that are taught in the class like Lists,Sets,Tuples, dictonaries,Strings,Loops,Functions,Classes, Inheritance, WebScraping.

## **Question 1:** Write a program that computes the net amount of a bank account based a transaction log from console input. The transaction log format is shown as following:
### **Suppose the following input is supplied to the program:**
###   **Deposit 300**
###   **Deposit 250**
###   **Withdraw 100**
###   **Deposit 50**
### Then the output should be : 
###  **Total amount -500**

 ### Approach Followed: Here, we have iitialized the variables that we are going to consider in our program and then given the choices for Depositing , withdrawing, Calculating total of a transaction log and to exit from task.
User chooses his option and then based on type of transaction choosen, 'total' variable will be modified based on the deposited or withdrawl.
And finally we are displaying the total.

Source Code:

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques1_code.JPG?raw=true)

Output :`

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques1_output.JPG?raw=true)

## **Question 2:** Suppose you have a list of tuples as follows:[( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]Create a dictionary with keys as names and values as list of (subjects, marks) in sorted order.{John : [(‘Physics’, 80), (‘Science’, 95)]Daniel : [ (’History’, 75), (‘Science’, 90)]Mark : [ (‘Maths’, 100), (‘Social’, 95)]}

### Approach Followed : Initially we have inputted a list which have tuples as elements. Based on comparing the name, if the names are equal, we are appending the marks and subject as a tuple to the list2 for every iteration. And then assigning this to dictonary considering name of student as key and list as value.

Source Code:

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques2_code.JPG?raw=true)

Output :

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques2_output.JPG?raw=true)

### **Question 3:**  Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".Find the list of students who are attending both the classes.Also find the list of students who are not common in both the classes. Print the both lists. Consider accepting the input from the console for list of students that belong to class “Python” and class “Web Application”.

Source Code :

[SourceCode ](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/source/sets.py)

Output :

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/question3.PNG?raw=true)

### Question4 :  Given a string, find the longest substring withoutrepeating characters along with the length.Input: "pwwkew"Output: wke,3

Approach followed : Here, we have ued the enumerate() function, which is used to iterate through a list while keeping track of the list items' indices.

Source Code: 

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques4_code.JPG?raw=true)

Output:

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/ques4_output.JPG?raw=true)

### Question 5:  Write a python program to create any one of the following management systems. b.Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)Prerequisites: a. Your code should have at least five classes. b. Your code should have _init_ constructor in all the classesc. Your code should show inheritance at least onced. Your code should have one super calle. Use of self is requiredf. Use at least one private data member in your codeg. Use multiple Inheritance at least onceh. Create instances of all classes and show the relationship between them.

Approach Followed : Based on the questions asked , we have used the inheritance concepts, used __init__ Constructor, called super method, used self keyword and created five classes. We have the Library Management System Example.

Source Code: 

[Question5_SourceCode](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/source/library.py)

Output : 

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/question5.PNG?raw=true)

### **Question 6 :**  Program a code which download a webpage contains a table using Request library, then parse the page using Beautiful soup library. You should save the information about the states and their capitals in a file. Sample input:https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_StatesSample output:Save the table in this link into a file

Approach Followed : with the use of beautiful soup, we just retrived the data from the page. The page consists of table with name 'wikitable'. Using this table name we extracted the information about the states and their capitals and we saved them as a text file.

Source Code:

[Question 6 SourceCode](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/source/soup.py)

Output :

![](https://github.com/BinduMadamanchi/Python/blob/master/lab%20assignments/lab%201/documentation/question%206.PNG?raw=true)




