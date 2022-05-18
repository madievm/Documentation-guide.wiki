## Introductioni to Web APIs

API = Application Programming Interface
How two pieces of software communicate with each other.

To document structured data is the foundation of Web API documentation. 

API documentation is different than end-user documentation.

It is a menu of what to order. 
You tell the server what you like, and it is brought to you.

You would like to GET data. 
Companies provide data through the use of their APIs. 
Companies provide documentation (a menu) that explains what data is available, and how to ask for and GET that data. 
You request the data you want from the API and it goes and gets it for you, like a server at a restaurant. 

In other words: Data is obtained through an API by companies publishing documentation indicating which data is available and how to request it. 

An integrated development environment (IDE) is software for building applications that combines common developer tools into a single graphical user interface (GUI).

SOP is a protocol intended to provide security for APIs. 

### The request and response cycle

### Request

The client: you and your web browser. 
↓
Send a GET request to the server
↓
Server

GET is only one of the requests. There are a number of request options using the HTTP protocol, and they are often referred to as verbs. 

#### HTTP Request Verbs
Request action options

GET - Most common. To GET data sent to you. 
POST - To request update data on the server.
PUT - To add completely new data to the server. 
DELETE - To delete data from the server. 

### Response

After we make a request to the server, the server will send back data to us. 

**What format will that data come in?**

Two main data formats:

- XML<br>
`<root>`<br>
&nbsp;&nbsp; &nbsp;&nbsp; `<name>Madeleine</name>`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`<city>Stockholm</city>`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`<hobby>APIs</hobby>`<br>

- JSON<br>
`{`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`"name": "Madeleine"`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`"city": "Stockholm"`<br>
&nbsp; &nbsp;&nbsp; &nbsp;`"hobby": "APIs"`<br>
`}`
JavaScriptObject Notation
Formats the data like an object in JavaScript so it can be easily used in web project

Made up of key-value pairs
Must be inside a quote, separate by a colon
Key-value pairs are separated by comma
All key-value pairs are contained inside curly brackets.

***

**Why do we need good API documentation?**

 

API features
Mashups
- API allows developers
- Brings data together, for example map and list of public beaches. 




