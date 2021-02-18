Name: **Mehmet Acikgoz**

Student Id: **01**

**Lesson Overview:**

# Angular

In this lesson, we are going to discuss the importance of Angular and elements of Angular (components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives)

### ICP Plan 
* To build a web page which shows the To-do application

* Develop a basic countdown timer application using Angular elements. It continuously decrements display of the months, days, hours, minutes, and seconds to a user-entered event.

**Programming elements** : Angular, HTML

[More info ](https://www.freecodecamp.org/news/data-binding-in-angular-explained/)

## In Class Programming (ICP)
### Task 1. ToDo List: 

[Please find the source code in here](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/SourceCode/my-todo-app.zip)

The following HTML code shows the layout of the ToDo List web application. We see that there is a form for data entry and  there are 2 tables, each of which is used for the display of either results of entry. The form has 2 input fields and 2 buttons. The button "Add To List" is used for adding to-do list in the table. The second button is used to display the timer.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-3.png)

The functions to handle the operations the user does with each task is in the typescript file below. Each new task is added into the list, finished task is pushed to completed list and tasks can be deleted from both the tables at any time.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-2.png)

Below we see the web application , initial stage

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/1.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/2.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/5.png)



![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/4.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/6.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/7.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-4.png)
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-5.png)
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-6.png)
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-7.png)
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-8.png)














4 tasks are added with specified priority, they are in in-progress table




If the tasks are marked done, they are moved to completed table




The tasks can be deleted from both tables.

### Task2 : CountDown timer

The below file shows the typescript file where the functions for countdown timer is written. The countdown timer's logic is that it subtracts the specified date and time from present time and displays the remaining time in terms of days hours minutes and seconds

The HTML layout where the timer is displayed is also shown


![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/ws-1.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_05/Documentation/3.png)

The timer counts down from September 26th 2020 12:00:00 time which is set. As we can see, for the whole time the timer keeps counting down.





