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
<h1 align="center"> 🌟Mind Mapper </h1>
<p align="center">
An extension where you get all the major topics discussed and individual user's sentiment on that topic in a mind-map visualization.<br>
<span class="text-purple" style="font-family:Papyrus; font-size:4em;">Convert your unread chats to a simple and easily visualizable graph so that you don’t have to miss out on a plan.</span><br>
A tool to showcase your a chat-history in a graphical representation.<br>
</p>
<!-- ----------------------------------------- Section-2: Technical Explanation ----------------------------------------- -->
<h2 align="center">Propose System</h2>
<span align="center">
<img width="100%" height="600" src="https://github.com/Chinmay-395/Mind_Mapper/blob/main/github_meta_data/proposed_system.gif" alt="gif-animation">
</span>
<h2 align="center">System Design</h2>
<span align="center">
  <img width="100%" height="700" src="https://github.com/Chinmay-395/Mind_Mapper/blob/main/github_meta_data/system_design_new.png">
</span>
</p>

<div class="color-text-primary mb-2">
  This text is purple, <a href="#" class="text-inherit">including the link</a>
</div>

# Tools used

1. MERN + GraphQL
2. Socket-IO
3. React-graph, react-graph-vis, react-digraph and React-flow-render
4. Neo4j for graph database
5. Symbl.ai
6. scikit-learn & Tensorflow
7. IBM + AWS + Heroku





Why not store the messages of the user in Neo4j --> because we don't know exactly which user is replying to which and assessment of the message in real-time will be time consuming; besides we need to find out the relation between topics discussed rather than being updated with the latest message.

NOTES FOR THE TEAM:-
* https://stackoverflow.com/questions/15114997/using-mongodb-and-neo4j-together
