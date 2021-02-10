Name: **Mehmet Acikgoz**

Student Id: **01**

**Lesson Overview:**

# JavaScript, jQuery

We briefly look into object-oriented JavaScript along with jQuery. We also learn how to access APIs using jQuery

[More info ](https://flaviocopes.com/jquery/)

## In Class Programming (ICP)
### Task 1. Hover Image: 

[Please find the source code in here](https://github.com/acikgozmehmet/Web-Mobile_Programming/tree/main/Web/ICP_04/SourceCode/Hover)

The Html code is given below. The javascript file, hover.js is linked to the html file. There are 3 different images and their urls are given in the img tags. The functionality is to  change the image and the text on the main image anytime when image is hovered. This functionality is done with upDate(this)  and unDo() functions.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_1.png)

I created the variables myElement and originalText to hold the address of the element and the original value of the text in the window. When I hover the image, the src and alt values of the image are copied to the attributes of myElement.

When I move the cursor away from the image, it returns the original image and the text.
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_2.png)

Here is the css file for styling.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_3.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_4.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_5.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_6.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_7.png)

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/1_8.png)

### Task2 : GitHub User Finder

[Please find the source code in here](https://github.com/acikgozmehmet/Web-Mobile_Programming/tree/main/Web/ICP_04/SourceCode/GitHubUserFinder)

The HTML page which takes the user name as input and displays that user's details. The jquery library is used in the task by linking to the HTML page along with the javascript file. The container holds the fields for the user's image and details.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_1.png)

The script.js file has document.ready which triggers getGitHubInfo function when a username is input. If the status of response from gitHub site is OK(200), the user is found and their details is displayed, else no profile message is shown.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_2.png)

When the XMLHttpRequest is invoked and it returns the response from the source site if the status code is 200.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_3.png)

Here is the css file for styling the page.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_4.png)

We see the main screen of the webpage below and type the username

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_5.png)

It returns the details on the page.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_6.png)

When the active link is clicked, the user's github page is opened in new tab.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_7.png)

If a non-existing user is entered in the input 

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_8.png)

It returns the message.
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Web/ICP_04/Documentation/2_9.png)

