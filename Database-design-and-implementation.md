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

**Thread table** saves the thread ID to the database and is used to point to the correct thread.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ID|Thread identification value|Integers|Numerical value which states what thread is at question|Unique, not null| Primary key|
|title|String|Max 200 characters|Thread title/topic|Not null| - |

**Message table** saves the message to the database and relevant information related to that message.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|message_id|Message identification value|Integers|Numerical value which states what message is at question|Unique, not null| Primary key|
|message_content|Message content|String maximum 500 characters|Message as a string|X amount of bytes, not null| - |
|timestamp|time of send message|Datetime value|Time of the message|not null| - |
|sender_id|Message sender identification|Integers|User id|not null, cascade on delete|Foreign key with user|
|thread_ID|thread identification value|Integers|Numerical value which states what thread is at question|not null, cascade on delete|Foreign key with thread|
|parent_ID|Message identification value|Integers|Numerical value which states what message is being repplied to|-|Cascades on delete, foreign key with message id|

**Reaction table**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|reaction_id|Reaction identification value|Integers|Numerical value that states which reaction is at question|Unique|Primary Key|
|reaction_type|Reaction type value|integers|Numerical value of which type of reaction this is|not unique, not nullable|-| 
|user_id|Reaction sender identification|Integers|User id|Not Unique, not nullable|foreign key| 
|message_id|Message identification value|Integers|Id of the message the reaction belongs to|Not nullable|Foreign key| 

**User table**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|-|Unique id for the user|Unique, not null|Primary Key|
|username|String|max 16 characters|User nickname|Unique, not null|-|
|password|String|max 32 characters|Hashed user password|Not null|-|

**Media Table**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|media_url|String|max 128 characters|Direct web URL to media|Unique, Not Null|Primary Key| 
|message_id|Message identification value|Integers|ID of the message that contained the media link|Not Null|Foreign Key| 

**ApiKey Table**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|key|String|max 100 characters|Hashed API key|Unique, Not Null|Primary Key| 
|user_id|Integer| - |ID of the user that the key is connected to|Nullable|Foreign Key| 

![ChatAPIdbmodel3](https://user-images.githubusercontent.com/44393530/222772550-7466d3a0-498b-47bd-937e-ea53e2b83b41.PNG)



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

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Thread & Message Class, Design and Integration of Database models|Joonas Tuutijärvi|4h| 
|Reaction Class, Design and Integration of Database models|Lauri Klemettilä|3h| 
|User Class, Design and Integration of Database models, Database and test scripts|Joel Rytkönen|4h| 
|Media Class, Design and Integration of Database models, Search for ways to implement media|Jere Kinnunen|4h| 
|||| 