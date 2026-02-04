# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

The queuing manager Web API offers different functionalities to different users. For registered establishment customer e.g. restaurants or night clubs The API offers updating the data meaning the establishment can input current people-counts in queues and current fullness data of the establishment. Registered users can also create new queues or places or delete those. The API offers to all users information like current predicted queueing times and fullness data for certain places. The predicted queuing times are based on a simple queuing theory based model / own implementation. The API could excist as a part of establishment website / reservation system to display the data for potential customers or anyone who is interested on the data. 

The establishments are called Places in the database. The Places can have multiple Queues such as VIP, normal, and by default the queue is set to null. The Place data includes the ID and name of the establishment, overall capacity of the place and number of people currently inside the establishment. Registered users have their ID, hashed password, and are connected to a Place that they manage. Although we are planning to implement users for the API system we are not planning to focus on the usability for the user.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

The system contains places and queues within those places. The API gives users queueing information such as times, amount of people, capacity of places. The API can push user given information to storage and update estimates based on the new info. This will mostly be the amount of people as well as other changes to places and queues. 

Information that is of interest to users are place names, their capacity and amount of people currently there, and the amount of people currently in queue. if there is more than one queue they are numbered and they can be given a type. The information can be displayed to many people at the same time.

The places have an id, name, capacity information and the amount of people currently there. Queues have an id, queue-type, amount of people and the place it’s connected to. 
The amount of people in queue together with simple models and calculations based on queueing theory will be used to estimate waiting times.

There will be additional information in the system about users for registration and authentication purposes. This does not need to be used but to make the system more widely usable the components needed to make the implementation will be included.

![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/pwp_diagram_v3.png)

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

An establishment could use a client application, where the establishment can update the current visitor count, so that the amount of people inside is more or less accurate. Amount of people in the queue can also be posted through the client. The collected data can be used by establishments to better the customer experience, for example hiring more staff for the most busy times etc.

A customer can fetch the data through a separate client and see, which bars are full and which are almost empty and what’s the situation with the queue.

Another potential client could be a simple sensor system, where sensors could keep track of arriving/leaving people and send the data to the API.

A noteworthy example of collected data is financial analytics, where the data can highlight, which places are thriving and which are not. Travel agencies could use the data from the API to find the most popular establishments in the area.


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

To deepen our understanding of API’s, we were instructed to find at least one API that resembles the functionality of our project. We began by searching for research papers and studies using Google Scholar as our search engine. The most successful search words were ”API queuing” and ”API parking hall”. 

When searching with the search word ”API parking hall”, we found an interesting master’s thesis, ”PARK HERE – A Web Based Application for Finding Available Parking Spaces in Tampere” by Omokaro Richardson Bob. The application’s main idea is to provide information of available parking slots in the Tampere region in real time. With this being said, one example of a customer is a car owner who is trying to find a parking lot. In practise, the user inputs a desired destination in the PARK HERE web interface first. After the user’s request has been sent, the information about available parking spaces near the destination will be acquired utilizing the Finnpark API (nowadays called Fintraffic API) on the server side. And finally, the results will be sent from the server to the client and displayed to the user via the web interface.

Omokaro’s application used two API’s in total, and one of them was the Fintraffic API mentioned earlier. The Fintraffic API is used by Fintraffic, public transport operators, parking operators, roadside displays, and other third-party applications. The API type seems to be CRUD REST, as it divides resources into collection and item URLs. Based on the documentation, there are five collections in total (Contact V1, Facility V1, Region V1, Operator V1, and Hub V1), and some general features, such as usage tracking or authentication.  The documentation also explains the API’s actions, such as reading, creating and updating by using HTTP verbs GET, POST and PUT, similar to the CRUD REST principles. And if we take a look at the Swagger documentation, we can see there are no links in the responses, which indicates that the Fintraffic API can not be classified as a pure REST type. 

To describe the functionalities of the Fintraffic API, imagine that the facility collection is a parking hall that has X amount of parking spaces available. The operator collection is the ”owner” of the facility, and the region is where the operator is located. The contact collection, on the other hand, includes the mandatory ”phone numbers” of the facility, such as 911 or 112. Last but not least, the Hub collection can be thought of as a map, as it holds the information on where public transportation can be taken after parking one’s car.


**Thesis link:** https://urn.fi/URN:NBN:fi:amk-2018120420006

**Fintraffic Parking documentation:** https://parking.fintraffic.fi/docs/index.html

**Fintraffic API Swagger documentation:** https://parking.fintraffic.fi/swagger/swagger-ui/index.html#/



---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We did not use AI.

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Planning & research |Amanda, Eira, Leon, Teemu|1,5h| 
|Setting up Git & Wiki|Teemu, Amanda|2h| 
|Project architecture|Eira, Leon|2h| 
|Overview|Amanda|2h| 
|Main concepts and relations (text)|Leon|1.5h| 
|Main concepts and relations (diagram)|Leon & Teemu|0.5h| 
|API consumers|Teemu|1.5h| 
|Related Work|Eira|3.5h| 
|Overview |Amanda|0.5h| 
|Related Work polishing after meeting|Eira|0.2h| 
|Overview|Amanda|0.3h| 
|||| 
|||| 