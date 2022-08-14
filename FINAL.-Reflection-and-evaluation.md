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
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---


The gaping hole in our API is obviously the hypermedia component. While our API works for a purpose just fine without it, would hypermedia make it much more versatile and arguably user-friendly. Without hypermedia, our API essentially a digitalised, relational dictionary, but you still need to manually look up (or guess) the page numbers to get more information on a specific article. For example, client GETs list of wines from /api/wines, sees a grape they want more data on, but in order to do that, client needs to find their own way to the grape through /api/grapes/grape. Hypermedia could give the client the instructions straight away, eliminating the need for head-scratching. The grape could be accessed in many ways, and something like /api/wines/wine/grape would make inspecting a specific wine more straight forward for the client. Hypermedia adds a new level of 'sophistication' to the API, and, keeping up with the dictionary metaphor, would elevate the dictionary to something a kind to Wikipedia, where the articles on which more data is available, as well as where that data is located, are readily given and no guesswork is required.

Something to also consider, would be more complex posting. The nesting of resources within each other was a bit problematic, and now that we are older and wiser, it could be a bit more flexible. As is, when a client POSTs a wine, grape, producer or any other resource with nested fields, if client has included values for the nested fields, the only allowed value is that of "name" (or "type" for wine_type). If the client includes more, the request is rejected as it doesn't pass the used schema validation. Allowing the client to include more data would make the API more user-friendly and efficient to use, if client could simultaneously post e.g., both a wine and a new associated grape instead of separately or having to patch the added grape with the rest of the data.




## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

The importance of planning is much proclaimed, yet in practice it still seems to be forgotten. We started of quite strong, we made a plan with time constraints for the first two deadlines and followed it. For the next one we made a plan but forgot the time constraint. And to clarify, by "planning" we mean proper "writing things down" sort of planning. This would have helped make the course more into a steady marathon than multiple sporadic sprints, especially towards the end of the course. 

On the flip side, we also learnt that even when things are planned out, plans are for guidance rather than absolute rules. Sometimes the planned, well-thought out way simply does not work and it's okay to take a new approach. On top of this, the importance of a "fresh pair of eyes" was definitely something very present through out our project. When each semicolon makes a difference, staring at the same page with the same eyes for eight hours tends to make one "blind" to one's own work. This is something we all know and is cliché, but seeing it yet again in action only reiterates its point. Had we remembered this, we would probably have communicated more and with a lower threshold and attacked issues together even more than we did.



## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---


The easiest part of the project was probably the database implementation. The objects we had were relatively simple and contained with unambiguous relations between them. This made transforming them into database tables quite straight forward. The nesting did cause some head-scratches for schema definitions and such, but worked out quite well in the end. Headache inducing issues included the inclusion of pictures for the wines, which seemed to cause problems every single time the pictures needed to be "handled" one way or the other. Another significant struggle was the deployment, as we decided to use Heroku, which, as it turned out, does not support Sqlite3 and therefore we had to go back and make changes to the database implementation. This was not that much of a struggle in the sense that it would have been difficult, but it was nevertheless extra unnecessary work that we could have avoided by planning ahead.



## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

A great thing about the course is that a project course actually includes a project. It is great that the project is chopped up into smaller chunks, and the individual deadlines are definitely something we can appreciate even though we did not experience them as we did the course in summer. The connection between the exercises and the course project is also somethings we appreciate. While the extensive documentation was annoying at times, we think it is still better to require more detailed documentation when learning to implement and plan out new things, as having to verbalise what was done and why makes things stick better. 

There isn't much we would change. Project courses often come up short with clear and sufficient instructions, but we feel that the instructions for this course were both of those things.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|Nanna & Henna|2h| 
