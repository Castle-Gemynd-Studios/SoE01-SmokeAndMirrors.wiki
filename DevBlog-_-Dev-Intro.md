# Development Blog - _Dev. Intro_
_Posted: 07 Jan 2021, 6:58 PM_  
_By: Gabriel Hanna_

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/Home)

***

Welcome to the first DevBlog entry for the _Smoke and Mirrors_ project! This section of the wiki is dedicated to helping those who are interested in coding 1) learn more about software development and 2) build a working app from start to finish.

Before I dive into any code, I'm going to discuss some methodologies that are going to be used when developing _Smoke and Mirrors_. The subjects discussed in this post will help provide a better background for other pages in the wiki. Though, I will briefly summarize the high-level concepts and leave some sources for additional reading at the bottom of the page.

This project will follow an Agile development methodology to ensure development goals are met. If you're new to coding, you might be wondering, "What is Agile, anyway?"

## The Method: Agile

To give an overview, according to Agile Alliance, **Agile** is a set of tools that focus on interaction with the end-user (in this case, players who use mobile and desktop devices), repetitive development cycles, and collaboration between team members _\[[1](https://www.agilealliance.org/agile101/)\]_. One major idea of Agile is a "continuous improvement mindset". Instead of using a traditional waterfall method, Agile encourages software developers to release functional builds that improve with each development cycle. One can imagine it as an ever-winding spiral staircase ascending one floor at a time versus a straight ramp made all at once. The spiral staircase is built in a series of iterations, each one building on the previous floor, while the ramp is built all at once. When a team plans an Agile project, they start with the basic functionality and continue to improve on it in later iterations (or cycles).

_(An Agile methodology can be used outside of the scope of software development, but this document will refer to the methodology in this context.)_

### Why use Agile?

An advantage to using an Agile method is adaptability. The team can respond to changes in stakeholder demands with more flexibility than with a waterfall project. If an escalator is constructed for a superstore and the height of the building suddenly increases, the construction team would need to make adjustments or decommission existing work on the escalator, which could be very expensive. While physical infrastructure is extremely unlikely to change this drastically, change regularly occurs in the I.T. field. It is vital that teams can adapt quickly, and Agile enables this.

### Agile Teams

Typically, an Agile team consists of a handful of individuals with multiple talents, enabling the team to carry out a variety of tasks _\[[1](https://www.agilealliance.org/agile101/),[2](https://www.agilealliance.org/glossary/team/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'team))~searchTerm~'~sort~false~sortDirection~'asc~page~1))\]_. For example, if an Agile team was gathered to build a web app using ASP.NET, knowledge of that framework is likely to be a required competency. This makes the team flexible and allows for collaboration to surmount obstacles where one individual alone might struggle. Another benefit is that any member can fill multiple roles in a project.

After the team has met and decided roles amongst themselves, they meet with a stakeholder or group of stakeholders to decide what work needs to be accomplished and members take responsibility for certain tasks. Though, it is important to note that the team ultimately shares the final responsibility of delivering functional and accurate results to the stakeholders.

One difference between the _Smoke and Mirrors_ project and other Agile projects is that this is currently a one-person endeavor. As such, the roles will be performed over a greater length of time to encourage higher quality.

## The Process: Scrum

With the Agile methodology comes a wealth of tools to use in projects. The **Scrum framework** is an Agile tool that helps teams achieve project milestones _\[[3](https://www.atlassian.com/agile/scrum)\]_. One of the key features of this framework is the **sprint** _\[[4](https://www.atlassian.com/agile/scrum/sprints)\]_. If the Agile project is a spiral staircase, a sprint focuses on the stairs for one floor. Sprints usually last two to four weeks and have _four stages_:
* **Planning:** The work for the current sprint is organized, using stakeholder feedback and user stories from the previous sprint.
* **Daily Scrum:** The "Scrum Master" asks three questions to everyone on the team.
  * _"What did you do yesterday?"_
  * _"What will you do today?"_
  * _"What's in your way?"_
* **Review:** The team presents the work accomplished in the sprint to stakeholders and collect stakeholder feedback.
* **Retrospective:** The team reflects on the progress of the sprint and identifies things to improve on in the next sprint.

After the retrospective, the sprint is complete, which means the team can begin the next sprint. The questions in the daily Scrum create transparency and identify obstacles keeping the team from moving forward.

## The Roadmap: Kanban Boards

During each sprint, an Agile team may decide to use a **Kanban Board** to visualize and organize their work _\[[5](https://www.atlassian.com/agile/kanban/boards)\]_. The board is a series of movable cards attached to columns or lists. The cards identify small tasks that need to be accomplished in a sprint. Where the team places a card on the board depends on its progress with the task.

In practice, the team could use a whiteboard, corkboard, or sticky notes on a wall. [Trello](trello.com), created by Atlassian, is a popular online tool for making Kanban boards, and this project has its own Trello board. _(This is not a paid sponsorship.)_ During the planning stage of a sprint, members would mark each task on a card and place them in a **backlog**. After deciding the scope of the sprint, members assign appropriate cards to a _To Do_ column on the board. The team may also assign specific members or roles to implement the task on a card. Then, the card is moved to the _In Progress_ column once the task has been started or the _Done_ column when it is complete. (Teams may name these columns differently.)

Ideally, all of the cards that are in progress are completed before the sprint review. If not, they are either moved to the next sprint board or discarded. The team can identify which cards were removed from the sprint and find ways to achieve them in the next sprint if the team decides the tasks fit with the sprint.

## Conclusion

All of these tools--Agile as a method, Scrum as a framework, and Kanban Boards as a map--serve as a foundation for the work in this project and future blog posts. It is important to keep in mind that no single combination of tools will work for every project. The combination depends on the project's scope and the team's capabilities.

With all of that, enough theory. Let's get to coding!

***

[Next: Agile in Action](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog_001-Agile-in-Action)

***

## Sources

1. [Agile 101](https://www.agilealliance.org/agile101/)
2. [Agile - Teams](https://www.agilealliance.org/glossary/team/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'team))~searchTerm~'~sort~false~sortDirection~'asc~page~1))
3. [Scrum - Overview](https://www.atlassian.com/agile/scrum)
4. [Scrum - Sprints](https://www.atlassian.com/agile/scrum/sprints)
5. [Kanban - Overview](https://www.atlassian.com/agile/kanban/boards)

***

[Back to DevBlog](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/DevBlog-_-Home)

[Back to Home](https://github.com/Castle-Gemynd-Studios/SoE01-SmokeAndMirrors/wiki/Home)