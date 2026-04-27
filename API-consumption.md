# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
Our client application is a frontend for our RESTful API that is designed for human use. It provides visual UI for viewing, creating and  manging queues stored in the database. The frontend client calls all of the RESTful API's endpoints in a logical way. You can navigate the web application from recources to other and manage the queues without further knowledge of the API itself.  We used JavaScript with html to code the client. 

As the client was done, it was hosted with the API (previous deliverable) on a virtual machine. The setup is quite straightforward since basically after the API is deployed, you have to add a root for the client files in nginx config and make sure that you have separate routes for the api and the frontend. You also need to make sure, that the frontend tries to contact the API through the correct URL. All of this is streamlined using a script, which can be run after setting up the API (also has a script) in your desired deployment environment. More information can be found in README.md in the project root.

---
### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

|**Use case** | **API recource(s)**|
|:-----------:|:------------------:|
|View all places by location| GET |
|Create a new place| POST |
|View a place| GET |
|Edit a place| PUT |
|Delete a place| DELETE | 
|Create a queue| POST |
|Edit a queue| PUT |
|Delete a queue| DELETE |


![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/Use_case_diagram.jpg)

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_initial_plan.jpg)
---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/queuing_manager_diagram.png)

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_home_page.png)
---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_create.png)
---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_bar1.png)
---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_edit_bari1.png)
---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_new_queue_bar1.png)
---
![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/client_edit_queue_bar1.png)
---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

:pencil2: *Write your description here*

NOTE: The auxiliary service is not implemented in any way. The following is just a description of possibilities.

The auxiliary service in question could be a sensor support. Since our API's use case includes keeping track of people counts of places and queues, using a sensor would be a realistic next step. It can be described quite simply: An establishment has a motion sensor that could count the people passing by and update the count in certain intervals to the API. If implemented, the communication could be done using MQTT (for example HiveMQ), where the API would subscribe to the sensors in use, and the sensors would publish information for the API. The API would then update the specific establishment/queue accordingly. 

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

Used copilot to help me setup ESlint to use it for linting JavaScript prompt: "how to use eslint to check this code in terminal?" and "should these lint tools and init scripts be in gitignore or should i initalize these for all of the project for all developers". These gave me step by step instructions to setup the ESLint and also gave me snippet to put into Gitignore.

Debugged home.js with ChatGPT as I generated the code with it. Promt for debugging:

```
tested http://localhost:5500/templates/home.html and got 

QueuingHub 
Locations 
City1 
[object Object] 
[object Object] 
[object Object] 

City2 
[object Object] 
[object Object]

Why this happens?
```
ChatGPT answered that "You are rendering objects directly as text". I edited the code to handle places as objects and to convert strings to JSON if needed, according to the step-by-step instructions provided.

Used Chatgpt as help when debugging form.js, create.html, and edit.html.

Used Copilot to document all Client javascript code prompt: I need to document my jacascript code can you write comments to the code as descibed here: For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail) //cut the code out

ChatGPT was used for making the style for establishment.html and to generate establishment.js, more detailed prompts are discussed in the docstrings of the files.

Claude was used to streamline the scripting process for the client_setup.sh script. It was prompted with the commands I used myself, resulting in mostly stylizing the script with echo calls and some neat features, like parameters for the script.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Ideation of Client structure|Amanda, Eira, Leon, Teemu|1,75 h| 
|Client structure, labour division and independent research| Amanda, Eira Leon, Teemu| 2h|
|Studying JavaScript, implemented client api.js|Amanda|4h| 
|Studyed and Initalized ESLint for project|Amanda|1h| 
|home.js ans home.html|Eira|2h| 
|Javascript and html for create and edit pages|Leon|3h|
|Group work on client|Amanda, Eira, Leon, Teemu|3,5h|
|Error messages for Input validation|Leon|0.5 h|
|Code and documentation|Leon, Eira, Amanda, Teemu|3h|
|Added docstrings|Amanda|0.5h|
|Setting up the client to run on home server, scripting|Teemu|6h|