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

|  Resource name       | Resource URL | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|All establishments|"/places/"    |Shows all establishments|GET, POST|Yes|
|A specific establishment|"/places/<place:place>/"|Shows information of a specific establishment| GET, PUT, DELETE|Yes|
|All queues of an establishment|"/places/<place:place>/queues/"|Shows all queues of a specific establishment| GET, POST |Yes|
|Queue type|"/places/<place:place>/queues/<string:queue_type>/"|Shows the type(s) of queue(s) of a specific establishment|GET, PUT, DELETE|Yes|
|Locations|"/locations/"|Returns all places in each location|GET|Yes|
|Location places|"/locations/<string:location>/"|Returns all places in specific location|GET|Yes|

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

Making the database testing revealed a minor flaw in our database models. We had forgotten to include unique=true in our user model and useList=false in place model to create a one-to-one relationship. That was fixed and then tested.

Regarding the resource tests, implementing them was a bit tedious, but rewarding after seeing Pytest running every test with no failures. The process of implementing the tests was mostly going back and forth, debugging both the tests and the initial implementation of all features.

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

The Queuing Time Manager API is created for a Programmable Web course that focuses on REST APIs. For example, our API meets the addressability principle. In the course material, addressability is defined as ”everything should be presented as resources with URIs so that every possible action can be given an address”. Addressability can be seen, for example, in the API resources. Every resource has a unique path:  

```
api.add_resource(PlaceCollection, "/places/" ) 
api.add_resource(PlaceItem, "/places/<place:place>/") 
api.add_resource(QueueCollection, "/places/<place:place>/queues/") 
api.add_resource(QueueItem, "/places/<place:place>/queues/<string:queue_type>/") 
api.add_resource(LocationCollection, "/locations/") 
api.add_resource(LocationItem, "/locations/<string:location>/") 
```

Our API also uses a uniform interface, as we utilize HTTP methods GET, POST, PUT, and DELETE to perform operations. The idea of the uniform interface is that the HTTP methods act as verbs of the API, and ”behave in the same standardized way”.   For example, in the file place.py, class PlaceCollection, the GET method returns a variable response_data, where the representation of an establishment is. The method does not change anything; it just gets the representation by calling the serializer function. In the same class, the POST method allows one to create an instance (aka a new establishment) that belongs to the PlaceCollection.  When we look at the other class, PlaceItem, we can see there is a PUT method. This allows one to replace the target resource with a new presentation, which, in practice, means changing the representation of an existing establishment. In the same class, there is also a DELETE method. It can be used to delete an establishment. In addition, our API may also utilize HTTP PATCH in the future.  

Statelessness in REST means that the server does not remember previous requests, and all requests sent by the client are independent of other requests. In our implementation, when a client first requests information about an establishment (e.g., Bar1), the API returns a URI that points to Bar1. After that, if the client requests information about Bar1 and Bar2, the API can't "reuse" the previous output from the first request. Instead, the API will have to go and search for the information again for both Bar1 and Bar2 because the API doesn't remember the client's previous requests. Therefore, there is no causal relationship between clients' requests 1 and 2. 

Connectedness is stated in the course material as follows: "there for each resource in the API, there must exist a path from every other resource to get there...". In our case, we display our linked resources in Place.serialize() function by using URI that connects to the relevant resource. 

```
        if short_form: 
            # get places URI
            uri = "/api/places/" + self.name + "/"

            return {
                "name": self.name, 
                "URI": uri
            }    
        
        return {
            "name": self.name,
            "capacity": self.capacity,
            "people_count": self.people_count,
            "place_type": self.place_type,
            "location": self.location,
            "fullness": fullness
        }
```
Our API supports HTTP structures to resources such as.

```
api.add_resource(PlaceCollection, "/places/" )
api.add_resource(PlaceItem, "/places/<place:place>/")
```

This allows the client to return from the individual resource to the collection that uses the same endpoint (/places). 

**MORE EXAMPLES IN README**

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
We use place name to find certain place and then get either places information or its queues. Initially we had `QueueConverter` that worked via `queue_type` but after testing we found out that if two estasblishments have same queue types like "vip" or "general" that converter finds the first one even though the query has been made for different establishment. This is demostrated in the python shell code below:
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

Two JSON schemas are used in our project to validate POST and PUT requests. 


The first JSON schema is for the Place resource. In the file database.py, we have made a method that produces a schema for the database model Place. 
```
@staticmethod
    def json_schema():
        """The sructure of the json data that the server accepts."""
        schema = {
            "type": "object",
            "required": ["name", "capacity", "people_count", "place_type", "location"]
        }
        props = schema["properties"] = {}
        props["name"] = {
            "description": "The name of the place",
            "type": "string"
        }
        props["capacity"] = {
            "description": "The maximum capacity of the place",
            "type": "integer"
        }
        props["people_count"] = {
            "description": "The current number of people in the place",
            "type": "integer"
        }
        props["place_type"] = {
            "description": "The type of the place, e.g. restaurant",
            "type": "string"
        }
        props["location"] = {
            "description": "The location of the place",
            "type": "string"
        }
        return schema
```

The schema has six properties in total, which are the following: name, capacity, people_count, place_type, and location. In addition, we decided to make all the properties required due to the information being valuable. The method is then called in the file place.py. In the class PlaceCollection, the json_schema() method call appears in a POST method. The picture below is a snippet of the beginning of the POST method:
```
def post(self):
        """Post method for PlaceCollection."""
        if not request.json:
            raise UnsupportedMediaType

        try:
            validate(request.json, Place.json_schema())
        except ValidationError as e:
            raise BadRequest(description = str(e)) from e
```

So, by validating the POST method gets the currently called JSON (request.json) and calls the method Place.json_schema() to check if it has the right structure. If not, the POST method raises a ValidationError. In addition, the method json_schema() is also utilized in place.py, in class PlaceItem's PUT method. The idea of the validation is similar to the previously shown POST. The code snippet below shows the beginning of the PUT method:
```
def put(self, place):
        """Put method for place."""
        if not request.json:
            raise UnsupportedMediaType
        try:
            validate(request.json, Place.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e)) from e

```

The other JSON schema is for the Queue resource. In the file database.py, we have made a method that produces a schema for the database model Queue.
```
@staticmethod
    def json_schema():
        """The structure of the json data that the server accepts"""
        schema = {
            "type": "object",
            "required": ["queue_type", "people_count"]
        }
        props = schema["properties"] = {}
        props["queue_type"] = {
            "description": "The type of the queue, e.g. VIP",
            "type": "string"
        }
        props["people_count"] = {
            "description": "The number of people in the queue",
            "type": "integer"
        }
        return schema
```
The method that produces the schema requires queue_types and people_count, and those are also the properties for the schema. The method is used in the file queue.py to validate if the currently coming JSON has the right structure. The Queue.json_schema() is called in class QueueCollection's POST method. The picture below is a snippet of the beginning of the POST method:
```
def post(self, place):
        """Post method for a queue."""
        if not request.json:
            raise UnsupportedMediaType

        try:
            validate(request.json, Queue.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e)) from e
       
       ...and the rest of the code 
```
And also in the class QueueItems PUT method. The code snippet below shows the beginning of the PUT method:
```
def put(self, place, queue_type):
        """Put method for a specific queue"""
        if not request.json:
            raise UnsupportedMediaType

        try:
            validate(request.json, Queue.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e)) from e
```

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

The general explanation for each GET method can be seen from the Implemented Resources at the start of the document.

Currently caching is implemented only in the /api/places/ GET method. It is the same as in Exercise 2 GitHub example, but a bit simpler and it has a timeout of 30 seconds (as a test). This was implemented mostly for the fun of it, since it's relatively simple and gives some idea about its usage. We are still in the process of deciding, whether a full caching implementation should be added or not. It's tricky to justify caching vs. no caching when trying to take into account the potential traffic if this were an actual API in production. Nonetheless, regarding our case, a short (5-15 minutes) cache feels like it would serve our purpose well. The caching time would probably be same for every GET method as a "universal" solution, since they're closely connected to each other (e.g, when a queue shortens, people get in, people_count changes). A more dynamic (and more complex) usage could include changing the caching duration depending on the weekday, since many establishments are a lot more busy during weekends.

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

Testing revealed we had issues with adding fullness info in a way that made sense so we asked chatGPT: "can i append fullness after calling serialize" and gave it our serialize function and get function. Based on the response we decided to add calculating the fullness straight to the serialize function.

We needed the coverage to ignore the db_populate.py file since it is not necessary to test it. Asked chatgpt "Does pytest have an ignore function so that the db_populate.py is not taken into consideration in the test coverage". It instructed to create a .coveragerc -file in the project root with this code snippet inside it:
```
[run]
omit =
    queuinghub/db_populate.py
```
---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API planning and work division|Amanda, Eira, Leon, Teemu|2h| 
|Get started on view functions|Teemu|1h|
|Implemented view functions, utils and api|Amanda|3h| 
|Added functions serialize, deserialize and json_schema for model Queue|Eira|1h|
|Serialize, deserialize, json_schema for Place model|Leon|1h|
|Pylint fixes, code layout, documentation, coding|Amanda, Eira, Leon, Teemu|3h|
|Fixing the API, documentation, implementing resource tests, locations resource, cache|Teemu|10h|
|Added pylint setupfile and tested things with it|Amanda|1h|
|Tested & modified how resources work (deleted queueconverter), wrote Wiki|Amanda|4h|
|Wrote wiki, schema validation|Eira|1h|
|Added logic for calculating the fullness of an establishment|Eira|1.5h|
|Studied caching and tried applying it into our situation theoretically|Amanda|3,5h|
|Implemented database testing and fixes to code|Leon|5h|
|Wrote wiki|Eira|3.5h|
|Group work: location, README, finalizing code|Amanda, Leon, Teemu|2,5h|
|Edited docstrings for public methods/functions|Amanda|1h|
|Edited project according to meeting notes|Amanda, Eira, Leon, Teemu|2h|
|Edited statelessness according to meeting notes|Eira|0.25h|
