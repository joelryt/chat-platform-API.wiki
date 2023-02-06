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

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later.

A really short version of an overview for the RESTful Web API could be:

“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“

</bloquote>

</details>

---

Chat platform API allows multiple different functionalities that are essential to web chatting platforms and enhance the experience. The API allows the users to write or send hypermedia such as pictures in to the chatting board. Users can create posts with under their username. Posts start new threads and people are able to reply in these threads to continue the discussion. Users can also react to posts for example by giving them a 'thumbs up.' Post can be deleted by the sender. Messages are available to anyone but only registered users are able to leave posts using the API.

The Chat platform API could be a part of any larger service that requires a simple text forum for communication. It is able to provide simple features that enable users to follow multiple threads of discussions along with some hypermedia features. It could also be used by a chatbot that could seek certain sentences from recent posts and provide automated answers for example as a part of a automated help desk.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API allows users to create discussion and chat threads. The platform will have all the opened discussion threads and all the replies that have been posted on each thread. Users can open new discussion or chat threads by sending a new message to the API that is not a reply to a previous thread. A thread is a list of messages containing the opening message, i.e., the first message of the thread and all the messages that have been posted as a reply to the opening message or to another reply inside the thread. A message can contain text, hyperlinks, and media. Users can also react to messages. A user has a profile with a unique username, that is shown with each message the user sends. The message history is stored for each user. Users can also save other people’s messages, and these are also stored in the user data. Users need to have a profile to send messages to the API. Without a profile, users can only read messages that other users have posted.

Below is a diagram that shows the relations between the main concepts of the API (users, messages, threads, reactions, media):

![API concept relations](https://user-images.githubusercontent.com/59693911/217023189-0979978e-8cc0-49af-948a-124888d65276.png)


The diagram below shows how the threads are formed:

![API main concepts](https://user-images.githubusercontent.com/59693911/215330469-58a05a9d-9989-496d-b5ce-dd50d99868fe.png)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

User of the application access the flask chat application through a client side window based on python flask web application. User can use the client side window to read previous messages, send messages and start new message chains. Communication with the client happens through python while user input to the web application. API is used to communicate between users device and the web page. Service build upon the application could be machine-to-machine based chat bot that could moderate the content and react to certain commands. This bot would be hosted or created by a third party moderating his communication thread. API would allow this communication between the bot host server and the web page.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



The Google Chat API is, at least on a brief look, somewhat similar to the one we are making. It is a pure REST API, as its interactions happen with the fixed operations GET, POST, PATCH and DELETE. It is not a hypermedia API.
The API's resources include rooms, the members of the rooms, messages, reactions to a message, media attachments to a message and the media resources themselves.
The messages in the API are posted into chat spaces, which are essentially chat rooms. The spaces have users as members. Messages are always part of a space, so even when two users message each other directly, the conversation is in a "space" with only the two people in it.
The messages can have media file attached to them. Files are first uploaded as a media resource and then attached to ta message as a separate resource. The users can add reactions to messages that have been posted. These reactions are Unicode strings for emojis.
An example of a client that uses the Google Chat API would be the service called Google Chat, formerly known as Google Hangouts. It allows for cross-platform chatting and seems to be heavily marketed towards business users. Additionally, it also features assigning tasks to the members of a space.


---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview|Jere Kinnunen|2 h| 
|Main Concepts and relations|Joel Rytkönen|2 h| 
|API uses|Joonas Tuutijärvi|2 h| 
|Related Work|Lauri Klementtilä|2 h| 
|||| 