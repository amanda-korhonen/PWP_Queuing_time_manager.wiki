# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Resource Name 1       |              |                      |                      |             |
|Resource Name 2       |              |                      |                      |             |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: *Write your text here*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

We define URL converters in `utils.py` file and call the functions in `__init__.py` where the api initalization and Flask app creation happens. 

In `api.py` we use `PlaceConverter`in these resources: 
```
api.add_resource(PlaceItem, "/places/<place:place>/")
api.add_resource(QueueCollection, "/places/<place:place>/queues/")
```
We use place name to find certain place and then get either places information or its queues. Initially we had `QueueConverter` that worked via `queue_type` but after testing we found out that if two estasblishments have same queue types like "vip" or "general" that converter finds the first one even though the query has been made for different establishment. This is demostrated in the code below:
```
>>> response = client.get("/api/places/Bar1/queues/")
>>> response.json
[{'queue_type': 'General', 'people_count': 0, 'place': 'Bar1'}]

>>> response = client.get("/api/places/Club1/queues/")
>>> response.json
[{'queue_type': 'General', 'people_count': 200, 'place': 'Club1'}, {'queue_type': 'VIP', 'people_count': 100, 'place': 'Club1'}]
>>> response = client.get("/api/places/Club1/queues/General/")
>>> response.json
{'queue_type': 'General', 'people_count': 0, 'place': 'Club1'}
```
This is one of the fallbacks of converters since we did the converters in a way that it finds the first one that fits the URL it can have these types of bugs. After finding this bug we changed the queue_type to string like so:
```
api.add_resource(QueueItem, "/places/<place:place>/queues/<string:queue_type>/")
```

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

Used Copilot to explain possible bug in our code. Propmt: "do I need to modify the queue converter since this code should be able to have same queue types in different establishment for example bar 1 has normal, vip and bar 2 has normal, with ticket and vip (_attached code from utils.py and api.py and queue.py_)". The AI noticed that there might be a problem when using QueueConverter.  
Quote from Copilot:
```
"This queries only by queue_type. If Bar 1 and Bar 2 both have a queue_type="vip", the converter could return Bar 2’s queue even when the path is /places/bar-1/queues/vip/. 
Werkzeug converters don’t see sibling path variables (like <place:place>) during to_python, so they can’t apply the needed scope."
```
Snippet of our code at the time:
```
class QueueConverter(BaseConverter):
    """Converter for Queue"""
    def to_python(self, value):
        db_queue = Queue.query.filter_by(queue_type=value).first()
        if db_queue is None:
            raise NotFound
        return db_queue

    def to_url(self, value):
        return value.queue_type
```
Then I started to test the code and found the bug desgribed in section `URL Converters` then I made modifications to the code according to the excersises and the suggestions I got from AI to fix get, put and delete that QueueItem had. Then tested things again and it worked like it supposed to. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API planning and work division|Amanda, Eira, Leon, Teemu|2h| 
|Get started on view functions|Teemu|1h|
|Implemented view functions, utils and api|Amanda|3h| 
|Added functions serialize, deserialize and json_schema for model Queue|Eira|1h|
|Pylint fixes, code layout, documentation, coding|Amanda, Eira, Leon, Teemu|3h|
|Fixing the API, documentation, implementing resource tests|Teemu|7h|
|Added pylint setupfile and tested things with it|Amanda|1h|
|Tested & modified how resources work (deleted queueconverter), wrote Wiki|Amanda|4h|
||||
