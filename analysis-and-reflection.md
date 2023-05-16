# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---
<strong>API</strong><br>
For our RESTful API, we noticed that it's not easy to fetch the username of a user for some another resource (e.g., sender of a message) because we are using user id as a foreign key in the other model tables but the user resource URI is using the username. So, if a client sends a GET request for a message, for example, it will get the user id in the response but that id cannot be used to find the corresponding user. To help clients fetch the usernames of the corresponding users that are linked to other resources, the username column should be used as a foreign key in the other model tables, so the username could be directly returned in the GET request responses.

<strong>Client</strong><br>
First of all, would be to implement all planned functionalities of the application. Foremost of these, would be new thread generation for obvious reasons. Another major improvement would be graphical interface, which could increase system demands, but would significantly improve usability of the application. More advanced GUI platforms could even change the workflow, so that instead of user manually browsing through different threads and actions in a set fashion, user could for example reply to a thread straight from the opening window. This leads us to further improvement, which is more possible actions for the user, such as observing your own replies and messages from the initial screen.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

Initial thought after the course is that the scope of the project should have been better planned and the group-work should have been coordinated better. For example, having a common vision for the application within the group on the day 1 would in our opinion simplify the project workflow and allow for more dynamic workflow, in which all members of the group could jump from task to task.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

During the project successes and difficulties were heavily tied on strength and weaknesses of the team members. Project was easygoing when task allocation was played to the strengths of the team members, while progress was sluggish when the one or more team member had to learn on the fly. Assignments were helpful on this regard, but differences in interpretation and recollection often forced other members to participate. 

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

We all felt that this 6 month course was mind numbimgly long. Not that there is really a way around it. There was reasonable amount of time given to complete each stage with other courses running in the background. Our group aimed for Grade 3 and we thought that the workload to reach that was manageable. We felt that the exercises were quite helpful during planning on how to move forward with the implementation. We learned a lot about database design, REST, project management etc. 

Having a stage for documentation was extremely helpful. As said previously, the course was long and we would often forget how we had implemented our database. Using the browser Swagger Editor probably saved hours of extra debugging.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Future work|Joel Rytkönen|1h| 
|Contributing to overall analysis and reflection|Lauri Klementtilä|1h| 
|Future work, Comments about the project, Lessons learnt|Joonas Tuutijärvi|1h| 
|Comments about the course|Jere Kinnunen|1h| 
|||| 
