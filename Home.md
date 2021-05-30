<!-- ----------------------------------------- Section-1: Problem ----------------------------------------- -->
<h2 align="center"> Problem Statement</h2>
<p>
<table>
<tr>
  <th>How planning should look like</th>
  <th>How it actually looks like</th>
</tr>
<tr>
  <td><img width="800" height="400" src="https://www.edrawsoft.com/mindmaster/images/howto/trip-plan-mind-map.png"></td>
<td><img width="800" height="400" src="https://i2.wp.com/blog.rescuetime.com/wp-content/uploads/2018/02/Slack-crazy-busy.jpg?resize=1000%2C486&ssl=1"></td>
</tr>
</table>
<p align="center">
Planning is not that easy; it usually take place on Slack/Discord/Microsoft-Teams for which we need to figure out variables, dependencies and pain-points.<br>
Thus, graphing out a plan can help but to do the same for 100s of unread messages can be daunting; 
</p>

<p align="center"><i><b>Basic Problems Require Overly Engineered Solution</i></b></p> 
<!-- ----------------------------------------- Section-2: Solution ----------------------------------------- -->
<h1 align="center"> 🌟Mind Mapper🌟 </h1>
<p align="center">
An extension where you get all the major topics discussed and individual user's sentiment on that topic in a mind-map visualization.<br>
Convert your unread chats to a simple and easily visualizable graph so that you don’t have to miss out on a plan.</span><br>
A tool to showcase your a chat-history in a graphical representation.
</p>
<!-- ----------------------------------------- Section-2: Technical Explanation ----------------------------------------- -->
<h2 align="center">Propose System</h2>
<span align="center">
<img width="100%" height="600" src="https://github.com/Chinmay-395/Mind_Mapper/blob/main/github_meta_data/proposed_system.gif" alt="gif-animation">
</span>


<h2 align="center">System Design</h2>
<span align="center">
  <img width="100%" height="700" src="https://github.com/Chinmay-395/Mind_Mapper/blob/main/github_meta_data/system_design_new.PNG">
</span>

<h2 align="center">Tools Used</h2>

- MERN 👉 To simulate a slack-app extension we created a chat-app (MongoDB: to store chat messages of a particular group)
- Socket-IO
- React-graph, react-graph-vis, react-digraph and React-flow-render 
- Neo4j 👉 Storing topics as nodes and sentiment as relational edge 
- GraphQL + Apollo 👉 API querying from neo4j
- Symbl.ai API for NLP
- AWS + Heroku
<!-- 
- IBM Watson 
- scikit-learn & Tensorflow
--> 
</p>
<!-- ----------------------------------------- Section-2: Extra Features ----------------------------------------- -->
<p align="justify">
<h2 align="center">Use Case</h2>
<ul>
<li>
User can figure out how feasible the idea is. 
<!-- ⇒ after performing sentiment analysis an AI can predict the likeliness of that idea coming to future based on the conversation and how long it continued (or other interesting parameters) -->
</li>
<li>A custom feature for all the users: Based upon your schedule/interests, AI can recommend idea</li>
<li>Check a user's availability which can be found using google-calendar APIs; on the day of that event planning.</li>
<li>Based on individual skill level directly associate a bug or an issue token to a contributor on GitHub(using GitHub-APIs or create a JIRA token).</li>
</ul>
</p>
<!-- ----------------------------------------- Section-2: FAQ ----------------------------------------- -->
<p>
<h2 align="center">FAQs</h2>

1. Why not store the messages of the user in Neo4j <br>
--> because we don't know exactly which user is replying to which message and assessment of any message in real-time will be time consuming and computationally heavy task; besides we need to find out the relation between topics discussed rather than being updated by the latest topic which is being discussed.
<!--
NOTES FOR THE TEAM:-
* https://stackoverflow.com/questions/15114997/using-mongodb-and-neo4j-together
* https://stackoverflow.com/questions/22038838/what-are-collections-in-cypher-neo4j
-->
</p>