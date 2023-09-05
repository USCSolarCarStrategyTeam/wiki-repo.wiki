### Google Drive
We use shared Google Drive as general purpose storage for datasheets, project design info, Google forms, drawings, etc. 

### GitHub
We use GitHub to store and version control code and KiCad project files.  
We also write official documentation detailing everything about the car in a dummy repo with GitHub’s built-in documentation feature. We may migrate this to a more robust solution in the future. 

[[Github Tutorial]]

[[Documentation Link]]

### Discord
Our team communicates using Discord. You should be invited as part of joining the team.  
We used to use Slack but Discord is easier to use (especially for meetings) and people are generally more responsive. Also Slack paywalls basic features. 

### Leadership and Subsubteams
I will keep this section generic.  
The electrical team is currently split into high voltage (HV), low voltage (LV), and solar. There will be a leader for each section and one of the three will also be the main electrical lead.  
HV is concerned with the battery, battery safety, power generation from the solar panels, power distribution, HV safety, and HV components.  
LV deals with LV power, LV boards and components, and telemetry.  
Solar deals with manufacturing, testing, and laying out solar panels.  
A fourth hidden division is controls which consists of high-level logic to manage everything. It’s likely closely tied to firmware (where control logic is implemented) and by extension, the LV team. But because HV and maybe solar require critical control logic, controls is more of a team effort. 

### Subject Matter Expert (SME)
This is more of an experimental idea at the time of writing this. We can assign people as subject matter experts where they are knowledgeable on a specific subject (ex. CAN bus). Thereafter, people can direct questions about that subject to the corresponding SME. Obviously multiple people should understand the subject, this is just to officially designate a point of contact. This is a thing from big companies, I’m not sure if it is necessary for our relatively small team. At the very least it would help organize the distribution of the load of onboarding and education. 

### Projects
Projects are discrete systems within the solar car that are under development. Projects are defined by their function, goal, requirements, and deliverables.  
To get a start on clearly defining a project, refer to the [[Project Cover Sheet Template]] and [[Project Requirements]].  
Generally, you want what I call a design doc or project breakdown for every project. This document describes everything about the project in great detail, focusing on showing and justifying all the design decisions made. The purpose is to document project details in one location for organization, design review, and posterity.

[[Project Design Doc Template]]

One nearly ubiquitous deliverable is a bill of materials (BOM). Simply a spreadsheet listing components you need for a project, their prices, and where to buy them. Try to consolidate distributors and prefer common, well-known distributors.

[[BOM Template]]

### Organization
To organize, delegate, and understand the numerous parallel projects for our complex system we use TBD  
Our basic Kanban structure is as follows: todo, in progress, waiting for review, complete. The categories’ meanings are obvious. Waiting for review is an optional column if you want further input from other people. Tasks in the Kanban should be discrete actionable items. If they are too general, you won’t be able to clearly define what state the task is in and accurately track progress. If it is too specific, the Kanban will be clogged with unnecessary information. Using Kanbans and project management in general is more of an art than a science. 

### Weekly Touchbase
At some point every week, every member should briefly summarize to a lead what they've done in the past week and what they plan on doing in the next week. Ideally, this takes place in the beginning of every meeting so everyone can be updated on what everyone else is doing and so we can find a time on everyone's schedules (only have to provide an update once a week). This is also a time to talk about any general ideas or concerns. Please feel free to participate in all discussions, even ones you aren’t directly involved in.  
During the meeting, we also update the kanban/other tracking software.  
After the meeting, I will post meeting notes so everyone can keep track of what they and other people are doing.  

### Ordering Parts
Contact a lead and then enter it into the ordering spreadsheet. Make sure to fill out all the columns. When ordering a part, explore different options and choose smartly. Mind the price, choose a reliable and well-known supplier, order extra backup parts as necessary. 

### Electrical Socials
In addition to team-wide socials, we may try having smaller socials with just the electrical team. Get to know everyone! Meeting people is one of the best parts of school design teams. 

### Onboarding
Note the interests of the new member. Doesn't have to be specific or definitive, just a starting point. Add them to the Discord, Google Drive, and GitHub. Direct them to the wiki on GitHub (motivation for migrating wiki: don’t want to add uncommitted members to the GitHub organization; it’s annoying to remove inactive members)  
Run workshops. Start broad and with interesting Solar Car specific information in an easy to digest manner. Save technical workshops for when people will actually need the info. 