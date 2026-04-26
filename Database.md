# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

**Place** model represents all the information that the establishment e.g. restaurant has. It contains name of the establishment, capacity and a count of how many people are currently inside the establishment. The place model connects to Queue and User models by connecting the establishment id to a certain queue(s) and a user in question. Place to queue have one-to-many relationship while place to user have one-to-one relationship.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|positive or negative whole number|an id number to identify a place|-|primary_key=True| 
|name|string|20 chars|name of a place|not nullable|-| 
|capacity|integer|positive or negative whole number|the number of customers that can be at the place at the same time|not nullable|-| 
|people_count|integer|positive or negative whole number|the number of people in the place|not nullable|-|
|place_type|string|120 chars|Type of establishment e.g. Restaurant|not nullable|-|
|location|string|60 chars|Location of establishment e.g. City 1|not nullable|-|


**Queue** model represents the attributes that the queue has, like the type of the queue for example "with ticket" or "vip". It also has the number of people in the queue at the time. The queue model connect to a certain place with the place.id Foreing Key.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|positive or negative whole number|an id number to identify a queue|-|primary_key=True| 
|queue_type|string|20 chars|the type of the queue, for example VIP|null by default, nullable|-| 
|people_count|integer|positive or negative whole number|the number of people in the queue|not nullable|-| 
|place_id|integer|positive or negative whole number|connects the queue table to a certain place using a foreign key|not nullable|ForeignKey("place.id", ondelete="CASCADE")| 


**User** model represents the information of the user who manages a specific place. It has the user id, their hashed password and the relationship to the specific place. 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|positive or negative whole number|an id number to identify a user who manages a specific place|-|primary_key=True|
|password|string|60 chars|the user's hashed password|not nullable|-| 
|place_id|integer|positive or negative whole number|connects the user to a specific place using foreign key|not nullable, unique=True|ForeignKey("place.id", ondelete="CASCADE")| 


![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/db_relation_v1.png)

:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI
Used ChatGPT to help with adding things to database, because it wasn't working.
prompt:
"how do i add things to the database such as more queues to place 1 after creation is done? i know i have to open python3 and do this: >>> from database import db, Place, Queue, User >>> from database import app >>> ctx = app.app_context() >>> ctx.push() what then?"


---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Descriped the database tables|Amanda|0.25h| 
|Discussed division of labor|Amanda, Eira, Leon, Teemu|0.5h| 
|Graph|Teemu|2h| 
|Wiki: writing database model in Table|Eira|2h|
|Coding, testing and writing README|Leon & Amanda|2h|
|Coding and testing|Leon|3h|
|Coding the database|Eira|1h|
|Fixing things after meeting|Amanda, Eira, Teemu, Leon|1h|