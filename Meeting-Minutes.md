## September 11 2024

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, abdullah amir, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer

Absent: None

Note taker: Layana

Notes: 
* Project overview document review
* Add search terms and links for competitors
* Go over checklist for documents to send to Prof. Rigby and have them signed by stakeholders
* New requirements document by stakeholder
* Set up meeting with stakeholders biweekly Mondays
* First iteration deadline and backlog discussion

Action items: 
* Finalize Project Overview document - competitors section
* Talk to stakeholders to sign the documents
* Plan time and place for Monday in person meeting

***

## September 16 2024

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer

Absent:  Abdullah Amir

Note taker: Renaud

Notes: 
* Team leader position was assigned to Lauren
* Discussed inviting the professor to our repo
* Created an agenda for the first official meeting with our stakeholders
* Discussed goals for iteration 1 
> * having all of the user stories written and planned for the next 2 iterations
> * having our github 90% set up a the minimum- including finishing the wiki and readme, setting up the board in projects section

Action items: 
* Everyone is responsible to attend or watch the lecture from professor rigby by wednesday afternoon before the stakeholder meeting
* Meet the stakeholders wednesday at 5:30pm for our initial meeting

***

## September 18 2024
### Initial stakeholder meeting

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer 


Note taker: Lauren 


Absences: Abdullah Amir

Meeting notes
* Stakeholder expectations: we are in charge of the design of the project, we have autonomy and they will approve of user stories
* The purpose is to build a web app for organizers and owners of buildings so they can gain info on the units


**First milestone:** 
> * Frontend: setting up structure, theme, and everything needed 
> * Backend: Redoing what they have but better, first priority is replicating whats there, testing it, and deploying it. Testing is very important- security is important since we are working with peoples homes
> * First milestone: all setup, core functionalities, auth, servers in each home need two password for the different accounts on them, they need to be stored securely but retrievable (AWS secret manager, azure vaults)



###  FRONTEND
**Figma link :** [Click here](https://www.figma.com/design/54z2LcOD4mrlQmhcbCurT5/Smartess_Web_App_1.0?node-id=0-1&node-type=canvas&t=EfAVurMtOx8Js2NA-0)

Complete a figma mockups before coding. The following are done:
* Landing page
* Sign in page
* Owner page- ticket part is done by him already

The following need to be done (David will send us a completed list)
* Alerts
* Discussion board
* Dashboard


**Tech stack**
* NextJS
* javascript/typescript, typescript is preferable
* React
* tailwind

**_By Iteration 1, we must have this done:_**
* Landing page
* Some simple navigation like sign in navigating to to dashboard
* Working on Figma mockups
* Set up the skeleton of the project for the files. Define all sections
* Launch app (nextJS) statically then move from there
* Get to know the libraries that can help with sign in process and stuff (Sending codes to email)
* No expectations for the design, up to us



Meetings will be 5:30pm wednesday virtual biweekly with stakeholders. Other details will come as we go along
***

## September 22 2024

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, abdullah amir, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer, antoine cantin

Absent: none

Note taker: Charles Eimer 

Notes:

* Identify different types of user personas 
* Identify / write out the user stories based on features / requirements
* Discussed follow up question for stakeholders based on user stories 
* Split teams up into frontend backend to discuss user stories in more detail

Action items:
* Finalize user stories, personas and documentation 
* Talk to stakeholders for follow up questions on features / requirements 
* Plan time to discuss question with stakeholders

***


## September 24 2024

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, abdullah amir, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer, antoine cantin

Absent: none

Note taker: Charles Eimer

Notes:
* Clarified requirements for user stories with stakeholders

Action items:
* Finalize user stories and assign to issues on git 
* Create personas
* Finalize wiki documentation 

***

## September 25 2024

Attendance: Lauren Rigante, Layana Tounsi, Abdullah Amir, Charles Eimer,Tuan Anh Pham

Absent: Antoine Cantin, Ryan Li, Renaud Senecal, Leo Brodeur,  Matthew Flaherty, 

Note taker: Tuan Anh Pham

Notes: 
* Need the deployment and testing plan
* Need to clarify the 4 user types with the stakeholders, there are contradicting infos with the requirements
* Some user stories can't be completed due to that confusion
* Will make user persona templates with our initial assumptions and then show them to the stakeholders for adjustments

Action items: 
* Assign doable user stories among us to be written following a certain structure
  * US1 (Lauren)
  * US2 (Layana)
  * US3 (Charles)
  * US4 (Tuan)
  * US5 (Ryan)
  * US6 (Abdullah)
  * US7 (Leo)
  * US13 (Matt)
  * US14 (Antoine)
  * US15 (Renaud)
* Some of us will make the personas templates (Lauren, Layana, Charles, Renaud)
* Some sections of the wiki pages aren't done so we need to finish them
  * Deployments Plan and Infrastructure
  * Infrastructure and Tools
  * Legal and Ethical Issues
  * Overall Architecture and Class Diagrams
  * Personas
  * Risks
  * Testing Plan and Continuous Integration

***

## September 25th 2024 [Backend Clarification Meeting of progress & work]

Attendance:  leo brodeur,  antoine cantin, ryan li

Absent: None

Note taker: Antoine Cantin

Notes:
* Clarified interpretations of stakeholder notes, requirements, expected communication architecture, ...
* Determined and clarified roles & infrastructure in first releases for hardware, middlewares, communication protocols
* Made plans for future migration for different type and distribution of persistence in some layers of architecture
* Made plans for future deployment on cloud and using other specific tools; Also considered grants, pricing etc for such tools.

Action items:
* Start working on certain Hub related tasks as github issues for next iterations 
* Make sure personas, use cases and any other project artifacts align with new interpretation of backend roles e.g. types of users, message broker setup with RabbitMQ, etc...
* Formalize personal docs, notes and the github wikis regarding architecture + infrastructure & tools
* Confirm new wiki pages are alright regarding some aspects of: Architecture, tools, CI/CD, Coding standards

## September 28th 2024 [Backend (Hubs & Home Automation system) Meeting]


Attendance: ryan li, leo brodeur, renaud senecal, antoine cantin

Absent: none

Note taker: Ryan Li

Notes: 
* Discussed about CI/CD workflow
* Discussed about RabbitMQ tools
* Discussed about current architecture and possible migration of architecture in the future
* Discussed about database options for long-term data storage independent of current supabase PostgreSQL
* Discussed about splitting team between website and hub

Action items: 
* Initial hub codebase
* Decision on future architecture
* Setting up possible meeting with stakeholder in person
* Overarching diagram changes
* Wiki changes

***

## October 2nd 2024

### **HUB Team Meeting**

Attendance: ryan li, leo brodeur, renaud senecal, antoine cantin
Absent: none
Note taker: Ryan Li

Notes:
* Making task for hub team
* Decided on what needs to be done first (logging system, server, setting up hub)
* Talking about security
* Formatter, linter, code name convention, test convention

Action items:
* Initial hub server set up
* Initial logging system setup


### **Web app Team meeting**

Attendance: Lauren rigante, layana tounsi, , tuan anh pham, abdullah amir,, matthew flaherty, charles eimer

Absent: none

Note taker: Charles Eimer

Notes:
* Added user stories to the backlog for Iteration 2 and 3
* Assigned user stories and tasks for Iteration 2

Action items: 
* Configure containerization for frontend and backend
* Configure Logging for project
* Set up CI pipelines
* Discuss Tailwind CSS, naming conventions,  the file structuring

Assign doable user stories among us to be written following a certain structure. These US must be written and discussed before EOS (end of sprint)
  * US 4.1 (Charles)
  * US 6.2 (Layana)
  * US 6.3 (Matt)
  * US 6.5 (Tuan)
  * US 5.1 (Lauren)

Assign Figmas to be completed and approved by David before EOS
* US 1.2 (Charles)
* US 3.1 (lauren)
* US 4.1 (lauren)
* US 5.1 (Lauren)

**Please read the user stories under requirement 3, and leave comments if you agree/disagree BEFORE tuesday when we present them to dave**

## October 9th 2024
### Joint Meeting:

Attendance: Lauren rigante, layana tounsi, leo brodeur, tuan anh pham, abdullah amir, antoine cantin, ryan li, matthew flaherty, renaud senecal, charles eimer

Absent: none

Note Taker: Layana

Notes:

* Standup round table to get team progress updates
* Discussed Docker Issue 
* Discuss logging and setting it up 

Action Items:

* None

### Website team meetings:
Notes:

* Versa set up
* Follow up Iteration 2 tasks and sort backlog
* Linking commit messages to issues 

Action Items:

* Finish iteration 2 tasks

### Hub team meeting:

Attendance: Whole hub team (Antoine, Leo, Ryan, Renaud)

Absence: None

Note taker : Antoine Cantin

Notes + Plan for next meeting:

* Talk and plan about hub team meeting next day (october 10th)
* Discuss options for hosting and early development in Go
* Discuss interactions between website gateway & routes and the hub backend

Action Items:

* Setup simple firebase/nosql mock db to add another layer of persistence to rabbitmq
* Keep setting up libraries and experiment... Branch out temporarily from hub/rabbitmq related branch & commits

## October 16th 2024
### Joint Meeting:

Present: Antoine, Abdullah, Charles, Lauren, Layana, Ryan, Tuan

Absent:  Renaud, Leo, Matthew

Note taker: Layana

Notes: 
* Hub follow up and backend structure discussion
* Round table for updates 
* Retro recap 
* Discussion about mongo DB and why it was chosen

### Website Meeting:

Notes: 
* Backlog planning for this sprint
* Figma task distribution for iteration 3
* Coding tasks distribution for iteration 3
* Responsiveness of dashboard
* Big & small search bar on dashboard page
* Pop up or page to individual tickets page - decided on page

Action Items:

1- update wiki pages to add MongoDB

2- Someone from Website backend to read US 3.1-3.6 and add the missing backend tasks

3- Do Figmas for next iterations:  

* US 3.1 (Layana)

*  US 6.1 (Charles)

4- Ask Dave about: 

   * The different search bars on the dashboard page

   * How they want the dashboard to act on mobile phones or smaller screens ( responsiveness )

5- Link #49 to US 6.4 on GitHub

6- Make a task on github for adding hover effect for buttons 

## October 17th 2024
### Backend Meeting:

Attendance: leo brodeur, antoine cantin, ryan li, matthew flaherty, renaud senecal

Absent: abdullah amir

Note Taker: Renaud

Notes:

* First bi-weekly meeting with backend stakeholder
* Discussed backend progress / what has been completed
* Answer any questions from stakeholder

Action Items:

* None

## October 23rd 2024
### Joint Meeting:

Present: Renaud, Ryan, Antoine, Leo, Abdullah, Matt, Lauren, Tuan, Charles, Layana

Absent:  None

Note taker: Abdullah

Notes: 
* Hub follow up and smartessweb discussion
* Summary of the hub and the web team.
* Discussion for how both of these sub-projects will communicate with each other.

### Website Meeting:

Notes: 
* Discuss about task division for backend
* Make PRs
* Discuss how and what tests need to be performed by release 1.
* Discuss deployment.

Action Items:

1- Reorganize Docker files for web side.

2- Implement backend side for the following pages: Start a project, Logged in Navbar, Unit Component.

3- Organize a robust API to allow communicatation between frontend and backend.

4- Deploy the server on vercel.

5- Make a task on github for adding hover effect for buttons 

## October 23rd 2024
### Backend Meeting:

Attendance: Antoine Ryan Renaud Leo

Absent: None

Note Taker: Renaud

Notes:

* Dividing work for mock hubs
* Message structure from Home Assistant events
* Talk about PRs/branches

Action Items:

* Create mock hub for those without physical hubs
* Create mongo db
* Create mock mongo hub to log events to mongo

## October 29 2024
### Website team meeting with stakeholders

Attendance: Charles, Layana , Lauren, Tuan
Absent: Matt, Abdullah

Notes: 
 Website progress demo and file structure

Action Items : None

## October 30th 2024
### Backend Meeting for PRs and Progress in architecture:

Attendance: Antoine Ryan Renaud Leo

Absent: None

Note Taker: Antoine

Notes:

*

Action Items:

* Merge Mongo PR
* Merge infrastructure PR
* Merge mock PR
* Split next backend tasks between one another
* Fix issues and agree on structure

## November 1 2024
### Joint Meeting:
Present: Leo, Layana, Lauren, Charles, Antoine, Ryan, Tuan, Renaud, Matt

Absent: Abdullah

Note taker Ryan

Notes
* demo discussion , splitting the video btwn hub and website
* planning for release
* grading scheme discussion
* Project biggest risk suggestions (safety and security) 

Action items: for release 1:
* Review wiki pages and get them ready for submission
* Add last part of read me -getting started guide
* Fill out peer evaluation ( 1 for each team member )
* Fill out slides
* Ask stakeholders to give us the pricing details for the project
* Fill out your designated section from the slides
* Finish testing and coding for the sprint

## November 6 2024
### Joint Meeting:
Present: Lauren, Charles, Antoine, Ryan, Tuan, Renaud, Abdullah

Absent: Layana, Matt, Leo

Note taker Charles

Notes

* Final Demo discussion
* Discussing Final release 1 plan 
* Adjustments and splitting remaining parts based on grading scheme

Action items: for release 1:
* Finish read me -getting started guide
* Finish demo slides
* Finish testing and coding for the sprint

## November 20 2024
### Joint Meeting + Stakeholders

Attendance: Antoine, ryan, lauren, layana , matt, Renaud, tuan, stakeholders

Absent: Abdullah, Leo, Charles

Note taker: Layana
Notes
* Discussed current progress with hub team and end goal
* Add TAs to repo -waiting to get respond from Leo
* QA with stakeholders: 

Q: branding name and logo to change? 

A: Keeping it based on stakeholder discussion

Q:  SH involvement with the project and user stories sign off? 

A: They still want to be involved, we can take decisions for pressing stuff but they are still willing to give feedback for Figmas etc. Qs related to how things work in terms of relationships we can take by ourselves moving forward

Q: Changing website to only org users accessible?

A: Yes we can definitely do that

Q: For tickets and chat functionality, hub users would be able to submit tickets from mobile app and we would receive them ?

A: Mock them in backend as if they were coming from another device, normally the goal would be that the tenants in the units would send tickets there

Q: Chat- users on website chat with mobile app users?

A: Yes that is the intended behavior 

* Having a smart system running for final demo will be managed by stakeholders if needed
* Asked stakeholders to provide a data template like a json for type of alerts etc for hub team to use in backend

### Backend Hub meeting

Present: Antoine Renaud Ryan \
Absent: Leo

Note taker: Antoine

Notes:
* 1-2 system wide whole feature to finish for close to release 2
* Start using more real HA events once stakeholders send them our way
* Start working on hub-backend "server" microservices to make full system wide feature work current real light switch HA event


## December 11 2024

### Joint Meeting

Present:  Layana, Lauren, Matthew, Renaud, Leo, Tuan

Absent: Abdullah, Charles, Ryan, Antoine

Note Taker: Layana and Lauren

Notes: 
* Went over feedback for release 1
* Talked about improvement points such as splitting our container into two
* Discussed next semester schedules and meeting time
* Updates from Hub Team 
   * New Hub and cameras Purchased independent from stakeholders which allows us easier access for coding and maintenance 
   * New video feature
* Website backend and front end follow up

Action Items:
 
* Fill when2meet for new meeting next semes
* Send receipts to school for reimbursement 
* Set up meetings with prof every 6 weeks

## December 17 2024 Hub Team - NEW VIDEO STREAMING ; NEW MAIN HUB TEAM ACTIVITY FOCUS DUE TO REARRANGEMENTS

Attending: Leo, Antoine, Ryan

**Note taker: Antoine Cantin**

> NEW MAIN HUB FEATURE: VIDEO SURVEILLANCE / VIDEO STREAMING DATA

### Main points and changes
- Two main features in rabbitMQ / Hub now will be: General Alerts and Video Streaming
- buy cheap/offbrand camera, handle locally like branded camera
- RTSP with selected frames or C/VBR in rabbitMQ 
- Knolwedge from COMP478 Image processing + COMP445 Networking  could be very relevant for streaming, networking protocols and video encoding
- Video encoding mechanisms and protocols to be discussed
- compression schemes, filtering in MQ, and frames/buffer encryption 

### Todos video streaming  
- Agree on protocol to interfance / to intercept frames/packets of video streaming data from most off brand video cameras
- Look for hardware funding from school (Camera and maybe RPI) 
- Wikis
- User stories
- Research notes video streaming / motion ML / video classification & purpose / data collection / etc...
- README and docs
- Further meetings with Hub team and eventually full team

### Important todo project-wide
- Explain Major Risk avoidance and this project pivot (i.e. the video streaming)
- Stakeholder and business focus shifted; why is it very beneficial at this stage

## December 27 Weekly Meeting
Attendance: Leo, Layana, Matt, Charles, Antoine, Ryan, Tuan, Abdullah, Renaud

Absent: Lauren

Note taker: Layana

Notes:
 
### Joint Meeting

- Went over next semester meetings plan: Decided to split into two meetings one for hub and one for website, and have on joint meeting once or twice a month 
  * Website Weekly Meeting: Tuesday 1:00 PM 
  * Joint meeting: As needed Monday 1:00 PM
  * Hub meeting TBD

- Catch up with hub team and get their latest updates

- Plan for stakeholder meetings moving forward

- Sprint release notes due date and discussion : We plan to have the release notes made by 28th 11:00 PM, all work to be done before that time 

- Reminded team to fill in retro for this sprint

### Website meeting 

 - Round table stand up

 - Individual unit page backend moved to S7
 
- Adding an org user to org US discussion and implementation plan

- Styling inconsistencies that need to be voted on 

### Action items: 

- Prepare for release and review release notes ( 1 person from each team ) to make sure they are accurate

- Decide on meeting times for Hub team ( potentially Tuesday 6.30 pm)

- Matt to write the new video streaming US and make an issue on github

- Abdullah to update the read me after new changes for containers

- Ping Stakeholders for sign offs

- Retro for sprint 6 

## January 7 Hub Meeting
Attendance: Leo, Antoine, Ryan, Renaud

Absent: None

Note taker: Ryan

### Notes:

- purchasing camera to use in hardware development

- finishing alerts so frontend can have access

- creating different types of alerts

- different video streaming protocols and networking technicals for use with smart home cameras

- assign tasks for alerts and hardware development

### Action items: 

- assign tasks for alerts and hardware development

## January 12 Hub team - PR reviews

Attendees : Antoine, Leo, Ryan, Renaud

Absences : none

Note taker : Antoine

### Notes

- Individually reviewing and commenting code and files section for important PRs due for the current iteration
- Meeting to hotfix some main branch history conflicts due to certain PR merges
- Setup and discussion of the new CI pipeline, conventions, linting, static analysis, etc... of Go Codebase

## January 14 Hub team

Attendees : Antoine, Leo, Ryan, Renaud

Absences : none

Note taker : Antoine

### Notes

- Weekly hub backend meeting. New iteration, task assignments 
- Each member shared progress and objectives. 
- Reviewed some of our research documents for video feature and some hardware configs for rtsp camera stream
- Planned priorities for Release 2

### Action items
- Complete generalized alerts on consumer side of Go rabbitMQ + On website backend: End to end iot event pipeline for release 2 !
- Work on wikis and update architecture (diagrams, research, wikis) for new changes to the video feature.

## January 14 Website meeting

Attendees : Lauren, Matt, Layana, Charles, Tuan, Abdullah

Absences : none

Note taker : Lauren

### Notes
- Welcome back conversations and catchup. 
- Discussion of the direction of the project and work timeline throughout the last third of capstone (after release 2). Will have a major focus on releases and bug bashes.
- Discussion of meeting with professor Rigby on a 6 week basis as suggested by him.
- Discussion of backend workload, as Matt will begin focusing his attention on the new video streaming feature
- Discussion of Release 2 coming up
- Discussion of extra features we would like to add to the project, as we believe we will have time to add those nice to haves in the future. IF YOU HAVE ANY SUGGESTIONS, LET US KNOW! write them in the backlog document!


### Action items
- Complete writing the detailed US that you were assigned to, including the task breakdowns. Make sure the task breakdowns are clear and create issues for them if necessary, so that i can split them up in the backlog
- Work has already been assigned on the board as usual, that is the work to be completed for this sprint, but keep in mind we will also need time and manpower to put together the presentation and address any improvements we need to make from last release
- BUG BASH! if you find any bugs- REPORT THEM, CREATE AND ISSUE FOR THEM. we are approaching our release to our stakeholder january 26 and the bug bash is important

## January 16 Hub team + Others; Several meetings

Attendees : Antoine, Leo, Ryan, Renaud, (Matt)

Absences : none

**Note taker : Antoine**

### Notes

- Viewed and discussed new architecture diagrams for rabbitmq pipeline; updated for generalized alerts and new video feature
- Discussed and debated new findings on various networking protocols related; Encoding and FFMPEG pre processing, and setup of RTC/RTMP stack
- Looked into optimizations of end-to-end alerts consumer, that is almost finished being implemented
- Hub team looked at each member's ongoing PRs and outstanding comments that needed immediate review for new hub and server features.
- Later meeting finalized objectives on the integration of rabbitmq exchanges

- Met with Matt to discuss his contribution to website-side of the video feature

### Action Items  
- Test and finalize integration of rabbitmq exchanges on server side (Direct for video, Topic for IoT events / generalized alerts)
- Finish generalized alerts on server side and website backend
- Initiate work on mock video feature for testing and developement purposes; follow configs and protocols decision,etc...

## January 21 Full team

> TODO

## January 21 Hub team - a couple of meetings

Attendees : Antoine, Leo, Ryan

Absences : Renaud

**Note taker : Antoine**

### Notes
- New Hub RPI and new Tapo Camera hardware, set up in other hub team member household. Look into configs and installation
- Discussed integration of video streaming feature in terms of design choices on the server-side; Likely configured soon to have a "ready" post-processing rabbitmq Queue that JS Website backend directly accesses through URI standard protocol.
- Discussed and reviewed final todos for generalized iot alerts and mock camera+hub due for Release 2 upcoming sunday
- Settled administrative tasks
- Planned to Reorganize the User stories and task system for hub team's github issues and PRs

### Action Items
- Setup new hardware and test old vs new config; *Reference the research google docs for more technicals on video streaming & networking*
- Prepare alerts with good design choice and integration for responsiveness on website side of things, with Release 2 in mind.
- **Every hub team member will relabel and re-enumerate their issues and PRs etc... to make it cohesive and coherent with website team's and our stakeholder+project requirements**

## February 4 2025 Hub Team

Attending: Leo, Antoine, Ryan, Renaud


**Note taker : Renaud**

### Notes
- Hub issues creation for future tasks
- RabbitMQ stream instead of queue for video streaming (https://www.rabbitmq.com/docs/streams)
- Refactoring website alert consumer for golang - see ryan implementation of consumption on webpage

### Action Items
- RabbitMQ stream instead of queue for video streaming (https://www.rabbitmq.com/docs/streams)
- Migrate consumers to golang
- Communicate with website to display alerts




## February 11 2025

### Website Meeting

Present:  Layana, Lauren, Matthew, Leo, Tuan

Absent:  Charles

Note Taker:  Lauren

Notes: 
* Discussed tasks for this iteration, what everyone is working on and their plans:
* Matt will be working on video streaming and hopefully push a PR by End of Sprint. He will also be working with abdullah on the adding organization user (temporary token)
* Lauren will continue with manage accounts (creating the registration page) and feedback
* Layana is working on enhancements (Landing page) and will add the filter and search bar for alerts
* Tuan will continue consumption page and create tasks for enhancements
* Abdullah has completed close tickets, will be working on forgot password and manage accounts (aiding matt)

* Discussed the  notification service and what exactly we want. will need to create some sort of notification bell at the top near the user navbar, which also has a hovering modal with recent notifs.

Action Items:
* Do the retros.
 
* Please go on the F&F feedback issues and create ACTIONABLE tasks for the feedback on your pages. There should be new issues created that are more specific(1 task/fix per issue)

**Title it  : Task- User Story- Short description.**

Please include it in the smartess board in the bug/feedback section. Assign yourself and a deadline.

Once you have created the necessary tasks for the F&F, you may CLOSE THE F&F ISSUE! 
- if there is a feedback you do not want to implement- as you think its an issue of personal styling preference and isnt actually a bug or enhancement, bring it to the team and ask their opinion. We can decide altogether if its worth our time. 
- If there are no tasks worth creating for that F&F issue, we can close the issue with a comment saying "Not fixing"

## February 24 2025; Meeting about new MQ Streams for website side

Present:  Antoine, Matt

**Note Taker: Antoine**

### Notes
- Presenting Antoine HUB5 T1-T2: New MQ Streams for fast replayable end-to-end video streaming
- Adjustments, What is going well, What needs improvement, etc... for the new camera stream pipeline
- Explanations and planning regarding docker, networking, architecture, integrating hub-camera-only to other parts of projects..
### Action Items
- Expand Antoine HUB5 T2 website js logic, test it, optimize... (Buffer control, async error handlers, web resources, web sockets retrials,etc..)
- Assign tasks on both frontend and backend website sides of things in hub-camera-only before integrating with rest of all webpages / backends (Even though they are already using same docker services and dependencies)
- Make issues and coordinate todos

## February 24 2025; Hub meeting about new MQ Streams
Present:  Antoine, Leo, Ryan, Abdullah

Absent:  Renaud

**Note Taker: Antoine**

### Notes
- Presenting Antoine HUB5 T1-T2: New MQ Streams for fast replayable end-to-end video streaming
- Explanations and planning regarding docker, networking, architecture, integrating hub-camera-only to other parts of projects..
- Discussed for different parts of pipeline, from hardware, to networking, to rabbitmq pipeline, to database, to website sockets,

### Action Items
- Assign tasks and make sure everyone up to date with HUB5 Video streaming end to end!
- Make issues, sub-issues etc... adequately assignment to people with the right deadlines and priorities
- Refer to Video streaming research docs and wiki again to integrate new parts of project etc...
- Make sure everyone concerned up to date with networking, containers, rabbitmq and user stories/requirements of video streaming

## March 16 to 18 2025; Long meetings for final hub tasks/todos
Present:  Antoine, Leo, Ryan, Renaud, Matt

Absent:  None

**Note Taker: Antoine**

### Notes
Assigned tasks, issues, discussed remaining issues between remaining releases and presentation \
See specific tasks and assignments below

### Action Items
- 1
Matt needs queue name in website-ready queue
- 1.5
Matt and Ryan Finish end to end alerts on real react page now (from console end to end TO the actual react webpage)

- 2
Leo
Server container -> Server-Dev 
Create Server-prod (For deployment of RabbitMQ server and MQ go codebase/pipeline src

- 2.5
Leo
Find way to deloy grafana logging ? Too much with or no with 2 Cams ?

- 3
Leo Presention Stay home?

- 3.5
Antoine setup RPI to bring to school for demo

- 4
Ryan and Antoine Poster see channel 

- 5
Antoine do Basic good-for-looks crypto/token to help with Security and privacy ("Unrestricted websockets")

- 6
Leo Liability Config for hub... Opt in Opt out for video streaming (Privacy things)

- 7
Renaud make whole website work and @Antoine once with docker logs, etc.. so he can do 

- 7.5
Antoine Integrate video-streaming hub-camera-only docker configs into the video streaming

- 8 
Ryan finalize integrating consumer (link Antoine's HUB5 issue + ryan's if he has any) , finish websocket and merge consumer camera only PR 

- 9
Antoine and Leo: Install Antoine camera in Leo's home setup to have 2 real streams

- 10
Renaud Motion detection finish most basic feature

## April 1st 2025; Hub team meeting(s) all day

Present:  Antoine, Leo, Renaud, Ryan, Abdullah

**Note Taker: Antoine**

### Notes
- Made presentation and established clips durations... demo aspects... what to show
- Fixed several Github LFS issues due to large mp4 and other files uploaded... 
- Fixed clone, DB, docker and other issues related to deployments...
- Had to redo some PRs when LFS issues were fixed for proper git x github history and main branch
- had to make repo public to recuperate wikis

### Action Items
- Record demo videos for EV presentation on April 3rd
- Prep alerts IoT devices as well as pages for demo
- Prep video/surveillance pages and devices for demo
- Finish integrate web x db x hub for deployment of full app on vercel
- Antoine find dog or in motion entity to record for Video streaming demo with tapo c200 Ant RTSP