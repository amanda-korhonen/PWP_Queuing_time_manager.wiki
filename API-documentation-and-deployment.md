# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---

Documentation can be found, for example, at http://floating-IP/apidocs

The floating-IP should be replaced by your public floating IP address that is assigned to the virtual machine.

Currently, the API is self-hosted (but not necessarily running) and the documentation can be found at https://queueapp.ddns.net/apidocs/

:pencil2: <em>Put the link to your API documentation here</em>


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

![alt](https://github.com/amanda-korhonen/PWP_Queuing_time_manager/blob/main/IMG/deployment.png)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---
To deploy our API, we used multiple tools to complete the setup. At first, we tried to deploy our API using cPouta and OpenStack. For the first attempt, the list of components and descriptions looked like this:

`The first tool used was VirtualBox to run a Linux environment on one's computer. By doing the deployment process inside the VirtualBox, the operating system in one's computer does not have to be compatible with Linux, and one doesn't have to worry about installing all the tools directly into their personal computer's operating system. The course staff had made a ready-to-use VirtualBox for the students. `

`The second tool used was Ubuntu. It acts as the operating system inside VirtualBox and provides the "environment" for services to run. We chose to use Ubuntu, since it was assumed and all the examples were for VirtualBox with Ubuntu. Ubuntu is also compatible with many tools that we are going to talk about later on. `

`To run the web API, we needed Python, our third tool. With Python, we were also able to install other required tools, such as OpenStack CLI and Gunicorn. The OpenStack was given and instructed on the course material. By utilizing OpenStack, we were able to create a cloud VM and manage cloud resources in cPouta. Other alternatives for OpenStack are Google Cloud Platform and Microsoft Azure. The cPouta provides us with a cloud infrastructure to run our VM publicly on the internet. `

`Gunicorn, on the other hand, runs the Python web application. It also handles the incoming HTTP requests. We used Supervisor to make sure that Gunicorn is running, also when updating the configurations. Other WSGIs that could be used are Waitress and uWSGI. When connecting to the VM remotely, we used SSH key pairs. That provided us a secure way to give remote administration rights and authenticate it. An alternative to SSH, could be a login with a password. `

`When we made the API visible so it can be found on the internet, we used NGINX. It handles static files and HTTPS and forwards the HTTP requests for Gunicorn. Other example tools that could have been used instead of NGINX are Apache HTTP Server and Caddy. `

`In addition, Git was used to download the repository where all the files for the API are, and our API uses Flask in its implementation. `


**NEVERTHELESS**, we ended up self-hosting the API and do not use cPota nor OpenStack. The self-hosting was done similarly using a Ubuntu virtual machine, setting up gunicorn, supervisor, and then nginx. One difference compared to the regular setup routine was to configure the virtual machine to use bridged adapter instead of NAT. After these steps, port-forwarding was done through the router, a domain name was acquired from noip.com and DDNS was set up from the router settings. Last step was to implement nginx to use HTTPS, which was done by applying for certificate files from letsencrypt.com.

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

:pencil:

We debugged a problem using Copilot where I was not able to put sudo password in Pouta VM. I asked '''
is this step mandatory I do not get my password right: exec su -p $USER _
'''
Copilot answered that the step was not mandatory and suggested that if I see the user using id everything is as it should be. That is because after failing the sudo password the Pouta VM disconnected me from it and after that the user became visible. 

AI (ChatGPT) was also used to streamline the setup scripts. It was prompted with the first draft of the script file, which contained all the necessary steps (listed above) to deploy the API. AI returned a neatly structured scripts for the setup process. The response contained some minor errors (mostly regarding dependencies) which were then fixed manually.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Started the .yml s|Amanda, Eira, Leon, Teemu|2h|
|Wrote documentation: Queue's and debugging|Amanda|4h|
|Group work: planning documentation & deployment|Amanda, Eira, Leon, Teemu|2h|
|Did Queue Item & Collection YML's|Amanda|1h|
|base.yaml & flasgger troubleshooting|Teemu|2h|
|Finished Place Item and Collection YML's|Eira|1h|
|location item and location collection YML's|Leon|1h|
|deployment|Leon, Amanda, Eira, Teemu|3h|
|Cleaning up repository and edited gitignore| Eira | 0.5h|
|edited readme and started deployment architecture diagram| Eira |1h|
|Readme and wiki|Eira|4h|
|Self-hosting the API, last-minute flasgger fixes| Teemu |5h|
|Edited Tools description according to the meeting notes|Eira|0.5h|
|Fixed PUT returns and test|Leon|0.75h|