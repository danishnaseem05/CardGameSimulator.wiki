### Return [Home](Home)
# 2020-12-10 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:00 pm**  
**Duration: 40 Minutes**  
**Attended By: Kevin, Gabe, Danish, Daniel, and Austin**  
* Meeting Topic: Thursday SCRUM Meeting  
  * Scrum Master: Danish Naseem
* Decisions:
  * If we have the time, making notifications exists on the front end, fading in and fading out (A hard MAYBE)
  * Integrating everything together
  * Improve our testing coverage
  * If it doesn't affect testing, then remove create piles button
* Scrum Updates:
  * Kevin
    * What have you worked on?
      * Making implementation on action cable as simple as possible
      * Making the game room as simple as possible
    * What impediments are you facing?
      * Making sure everything is committed, making sure the pull request is merged
    * What will you work on?
      * Making sure that action cable is fully integrated
      * Making show.html.erb into a partial
  * Daniel
    * What have you worked on?
      * Worked on the show hand feature with Danish
        * Show hand now accepts ajax requests, without reloading a new page 
      * Finish up the front end UI piece
      * Finished the back end piece
      * Finished the rspec tests
    * What impediments are you facing?
      * Problem with ajax
      * Jasmine testing
    * What will you work on?
      * Make a pull request 
      * Fix the merge conflicts
      * Making the center piles display content and are clickable
  * Danish
    * What have you worked on?
      * Worked with Daniel on the show hand feature
      * added ajax, which is working correctly without redirecting to a new page.
      * The show hand is updating the database too
    * What impediments are you facing?
      * Ajax
    * What will you work on?
      * Work with Daniel on making the center piles display content and are clickable
      * And integrating other parts if needed
  * Gabriel
    * What have you worked on?
      * Transferring cards to discards as a pop up on the screen. 
      * Created Discard pile 
    * What impediments are you facing?
      * None
    * What will you work on?
      * Remove the create pile button if it doesn't affect testing
      * Integrating the functionality together
  * Austin
    * What have you worked on?
      * Have the Heroku thing all set up
      * The bottom panel displays users cards
    * What impediments are you facing?
      * SASS
    * What will you work on?
      * Finish up the center section
      * Doing a lot of UI integration testing 


# 2020-12-8 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:30 pm**  
**Duration: 40 Minutes**  
**Attended By: Kevin, Gabe, Danish, Daniel, and Austin**  
* Meeting Topic: Tuesday SCRUM Meeting + Feature Demonstrating  
  * Scrum Master: Gabriel Douglass
* Decisions:
  * transfer cards will be a single button with a popup asking for source and destination piles
  * The team will continue to write Cucumber and Rspec tests to improve coverage
  * 'soft' deadline is Thursday to allow plenty of time for integrating features
  * UI has been overhauled and now React components are in the Game Room view
* Scrum Updates:
  * Kevin
    * What have you worked on?
      * Wrote tests for Action Cable
      * Updated project summary documentation
      * Helped Gabriel fix routing issue
    * What impediments are you facing?
      * unsure best route for updating multiple panels simultaneously during card transfer (how will top and bottom panels be updated if those piles are transferred from)
      * unsure how everyone wants to integrate the different features
        * asked questions about Show Piles 
    * What will you work on?
      * Go through pull requests to prepare for integration
      * Work on integration as new features are added
  * Daniel
    * What have you worked on?
      * Testing for room controller
      * integrating show_piles into the Game Room
    * What impediments are you facing?
      * slight confusion on exact goal for the center panel
    * What will you work on?
      * continue integrating show_piles
      * Improving test coverage
  * Danish
    * What have you worked on?
      * integrating show_piles into Game Room
    * What impediments are you facing?
      * Confused on whether or not to use AJAX for features
    * What will you work on?
      * Integrating show_piles into Game Room
  * Gabriel
    * What have you worked on?
      * transfer_cards_ajaxy feature and tests
      * draw_cards_ajaxy feature and tests
      * create_piles_ajaxy features and tests
    * What impediments are you facing?
      * Serious issues with features due to crazy routing bug --> Kevin found and fixed
    * What will you work on?
      * Make it so a discard pile is created upon game creation
  * Austin
    * What have you worked on?
      * Moved where React features are incorporated into UI
      * implemented the bottom panel that shows personal hand
    * What impediments are you facing?
      * how to handle the fact that Gabe's Hand must be private but also viewable by Gabe
    * What will you work on?
      * integrating features with React
      * cleaning up UI 

# 2020-12-7 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:45 pm**  
**Duration: 30 Minutes**  
**Attended By: Kevin, Danish, and Daniel**  
* Meeting Topic: Demonstrating Action Cable workflow 
  * Kevin was asked to provide a demo of Action Cable to help Danish and Daniel understand how they might use it.
  * Decided that Action Cable would be added in such as way as to minimize the amount overlap with other components. This way, others don't need to worry about Action Cable's implementation

# 2020-12-6 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:00 pm**  
**Duration: 55 Minutes**  
**Attended By: Kevin, Gabe, Danish, Daniel, and Austin**  
* Meeting Topic: Sunday SCRUM Meeting + Integration Planning  
  * Scrum Master: Austin Strom 
* Decisions:
  * 10 empty piles will be initialized in the center of the gameboard for public use
  * A list of currently connected users needs to be generated and available in the "show" page for rooms to facilitate other player interactions
  * Jasmine tests need to be added to JS code
  * The team will continue to write Cucumber and Rspec tests to improve coverage
  * Each member should send a message in Teams when their tasks are finished so that help can be given where necessary
  * Any added features **NEED** to follow TDD
* Scrum Updates:
  * Kevin
    * What have you worked on?
      * Worked on ActionCable and has the top information panel updating in real time with any pile edits
      * Worked on trying to set up Cucumber JS Driver
      * Created Jasmine testing infrastructure
    * What will impediments are you facing?
      * Ran into issues trying to set up Cucumber with JS
        * Decided all JS testing should be done in Jasmine
    * What will you work on?
      * Clean up ActionCable
      * Work on integration as new features are added
  * Daniel
    * What have you worked on?
      * Working to improve testing coverage of Rooms controller 
    * What will impediments are you facing?
      * Trying to test if a room is at capacity but the current user is set and can't be changed so there is difficulty in checking
    * What will you work on?
      * Integrating top panel of Room with Danish and Austin
      * Improving test coverage
  * Danish
    * What have you worked on?
      * Got Webpacker working on local machine
      * Worked on piles controller testing
    * What will impediments are you facing?
      * Not knowing when to start integration of show piles
    * What will you work on?
      * Improve testing of Piles controller
      * Integrate top panel of Room with Daniel and Austin
  * Gabriel
    * What have you worked on?
      * Fixed Webpacker issues on local machine
      * Working to see how React Components are integrated with the given code
      * Got popup working for transfer cards with checkboxes to select cards
    * What will impediments are you facing?
      * Webpacker has been finicky and was creating issues with the React views displaying
    * What will you work on?
      * Make draw cards utilize AJAX to further establish the SPA feel of the game
  * Austin
    * What have you worked on?
      * Compartmentalizing React Components to better comply with app structure
      * Developed integration plan for others moving pieces
      * Created Heroku link for final sprint
    * What will impediments are you facing?
      * None
    * What will you work on?
      * Work to show user hands in the bottom pane of the application
      * Work to generate buttons in left column of UI dynamically
      * Convert center piles to allow deck creation

# 2020-12-3 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:00 pm**  
**Duration: 30 Minutes**  
**Attended By: Kevin, Gabe, Danish, and Daniel**  
* Quick SCRUM Meeting
	* Scrum Master: Daniel Kelly
* Decisions:
	* None
* Austin
	* Will include next meeting

* Kevin
	* What was done?
		* Researched and played with integration process with React
		* Began setting up Cucumber tests to work with javascript
		* Helped Gabe debug webpacker issue
	* What will be done?
		* Finish setting up Cucumber testing for javascript
		* Helping the rest of the team with integration of their user stories to react UI
	* What impediments?
		* None

* Danish & Daniel
	* What was done?
		* Started writing test for rooms controller's show_piles action
	* What will be done?
		* Begin integrating show piles functionality into React UI
		* Write tests for rooms controller to increase code coverage
	* What impediments?
		* Encountered an issue when writing test mentioned above where get request doesn't reach associated controller action

* Gabriel
	* What was done?
		* Created a piles test
	* What will be done?
		* Fix local environment
		* Write tests to increase code coverage, particularly in piles controller
		* Begin making transfer and draw buttons on gameboard page functional
	* What impediments?
		* Webpacker issues in local environment preventing him from running the application

* Kevin spent some time explaining a basic overview of React 

# 2020-12-2 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 12:15 pm**  
**Duration: 5 Minutes**  
**Attended By:Kevin Steele, Daniel Kelly, Gabriel Douglass, and Austin Strom**  
* Meeting Topic: After-class meeting
* Issues:
	* Gabe: Issue with testing params used by controller.
* Decisions:
	* Game Board page used for screenshot requested by Customers.

# 2020-12-1 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:30 pm**  
**Duration: 90 Minutes**  
**Attended By: All Team Members**  
* Meeting Topic: Sprint 3 Meeting
	* Scrum Master: Kevin Steele
* Sprint Theme/Required Features:
	* Theme: Finish Up
	* Features:
		* React UI interactivity
		* Broadcasting
			* Which player transferred how many cards from what pile to what pile
			* When a player joins/leave
			* When a player makes their hand visible
		* Ajax:
			* Transfer, Draw, Create piles
		* Show Hand:
			* Need to show hand
	* What will we all be doing:
		* Austin: 
			* react modal to pass information simply
			* Physically putting cards in
		* Daniel:
			* Show Card UI
			* Show Hand
		* Danish:
			* Show Card UI
			* Show Hand
		* Gabe:
			* Work on making Transfer/Draw a One-page application
		* Kevin:
			* Finish action cable Broadcasting

		
* Schedule:
	* **Scrum Masters:**
		* 12-3: Daniel
		* 12-6: Austin
		* 12-8: Gabe
		* 12-10: Danish
		* Impromptu Meetings: Kevin
* Notes Going Forward:
	* TESTS. We need to have ~90% coverage.
		* Due to the requirements of high testing count, we should only implement what is truly needed
		* If you are done with your feature (or there is no required feature to be done), then make tests for uncovered code	
	* Update documentation. Please read Project Summary and add anything you can think of that's missing. There are the sections at the bottom of the page that do not have much info right now, so we need to add to those
* Action Cable:
	* We will need to make the game room a single page: or as much as possible
	* React will be handling the page update -> The page won't reload
* Card Implementation:
	* Show Hand: could have a card count, but do not show the hand at all. Then, if show hand is clicked, then the "View Player X's Hand" would be clickable
	* Remove Reset Game button
* Deadlines:
	* 12-3: Regression testing
	* 12-10: Soft-deadline for features
	* 12-12: Hard-deadline for bugfixes

# 2020-11-30 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 12:15 pm**  
**Duration: 7 Minutes**  
**Attended By:Kevin Steele, Daniel Kelly, Gabriel Douglass, and Austin Strom**  
* Meeting Topic: After-class meeting
* Decisions:
	* All Pull-Requests must be reviewed within 2 days of posting.

# 2020-11-19 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:00 pm**  
**Duration: 50 Minutes**  
**Attended By:Kevin Steele, Daniel Kelly, Danish Naseem, and Austin Strom**  
* Meeting Topic: Retrospective
	* Scrum Master: Kevin Steele
* Decisions:
	* All features finished after 10:00 PM will not be implemented. Done to have time to clean the Heroku deployment and documentation
	* Going forward, each member will periodically update Project Summary with new things they added and what they understand most
* Discussion:
	* Sprint Summary can be found [here](SPRINT2Summary)
	* Overview:
		* Many technical issues with testing frameworks
			* Particular issues with Cucumber and JS
			* Some issues with using Jasmine
			* Suggestion for Jasmine: Maybe look into new JS testing framework
		* Most features finished and implemented, but not fully integrated with each other
		* More structured approach to documentation suggestions


# 2020-11-17 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:30 pm**  
**Duration: 36 Minutes**  
**Attended By: All team member**  
* Quick SCRUM Meeting
	* Scrum Master: Kevin Steele
* Decisions:
	* Room UI will be handled by React. Austin's setup for React and Webpacker can be found [here](React-Webpack-Setup-Instructions)
* Austin
	* What was done? (Including work before last meeting)
		* Installed React and worked on PR
		* Developed base interface for Room setup
		* Setup staging pipeline for heroku
		* Did testing on card formatting
		* Created scoring page
	* What will be done?
		* making Heroku work
		* working with Daniel and Danish to integrate functionality
	* What impediments?
		* Issues with staging pipeline, heroku complaining
			* Fixing by: after inheriting from ActiveRecord migration => add rails version number that it was built for.
		* Depedency issues with React and Webpack

* Kevin
	* What was done?
		* Made Hidden password and secure password
		* Detailed how account creation failed
		* Fixed issue with session_token rebuilding on user edit (issue for Gabe), and helped Austin debug issues with React and Webpacker setup
		* Started work on Action Cable implementations for card transfer
	* What will be done?
		* Learning JavaScript to handle Action Cable
		* Mock Action Cable testing and creation
		* Merging and testing
	* What impediments?
		* Current Understanding of JavaScript is limited

* Danish & Daniel
	* What was done?
		* worked with Daniel to display piles
		* cards displayed on div menu
		* new migrate for the cards that has the unicode representation of the card
			* unicode to be used instead of the card name if the card is private. This way card knowledge is maintained behind the scenes without the card being shown directly
	* What will be done?
		* Finish writing cucumber tests
	* What impediments?
		* None so far

* Gabriel
	* What was done?
		* Worked with Kevin to fix session and room issue with the session_token
		* Worked on tying piles to rooms
		* Smoothed pile creation methods
		* Finished pile card count
	* What will be done?
		* Working to fix issues with dependencies with Austin
		* Setting yarn path correctly
		* transfer cards finishing
	* What impediments?
		* Rails/Yarn issues

### UI and Updates
Austin's UI of Base Game Room: [Found in Project Summary](ProjectSummary)

Daniel and Danish's UI of Cards Shown:
![image](https://user-images.githubusercontent.com/22684486/99477423-18629580-2918-11eb-9545-8a49563e2942.png)


# 2020-11-16 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 10:30 pm**  
**Duration: 18 Minutes**  
**Attended By: Kevin Steele, Austin Strom, and Gabriel Douglass**  
* Action Cable Discussion
	* Went over basics of how Action Cable would work with UI
	* Specifically discussed how card transfers would be sent to the server via current request methods, then all other players would be notified of the change by Action Cable.
	* Due to Action Cable's capability to distinguish game rooms and only broadcast to those in a specific room, it can be use to indiscriminately update the entire room of any change to the state of all card piles.
	* While it is not implemented yet, our hope is to use user_id and pile_id to maintain who is allowed to see a pile's content. This is subject to change if there is simple good method of implementation.

# 2020-11-15 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 7:00 pm**  
**Duration: 16 Minutes**  
**Attended By: Kevin Steele, Daniel Kelly, Danish Naseem, and Gabriel Douglass**  
* Quick SCRUM Meeting
* Kevin
	* What was done?
		* Worked alongside Daniel to update project to Rails 5
	* What impediments?
		* Work Schedule. Week cleared up to put more attention to project.
	* What will be done?
		* Working on learning Action Cable and implementing account stories (hidden passwords, invalid credentials, Dashboard reach-ability)
* Daniel
	* What was done?
		* Updated rails. Pair programming  with Danish on Visualizing Decks. Only have hashs right now
		* Also began learning Action Cable
	* What impediments?
		* Not full impediment, but stuck understanding at how ruby is calling the JS
	* What will be done?
		* More Visualizing Decks. More Pair Programming with Danish
		* Might add connextra stories
* Danish
	* What was done?
		* Recreated separate buttons for piles, then shows piles. If you have 2 piles and click on both, it shows both
	* What impediments?
		* Not full impediment, but stuck understanding at how ruby is calling the JS
	* What will be done?
		* More work on visualizing cards. More Pair Programming with Daniel
* Gabriel
	* What was done?
		* piles belong to rooms and rooms have many piles
		* Same with users and rooms
		* Piles have card counts now
		* Instead of view piles, piles and card counts displayed on game room page
		* working on draw cards
	* What impediments?
		* Difficulties with combining current iteration features. Conflicting resources
	* What will be done?
		* Filter/validation for counting the number of users in a room
		* More testing of features
* Other notes:
	* Meeting will be made soon between Kevin, Austin, and Gabriel to discuss implementation of Action Cable in room sessions. This will be used for Gabriel to move forward with his iteration stories.
	* Decision: Kevin can be the default Scrum Master if no Scrum Master is assigned.
	* Decision: All changes will be sent to a Staging Branch prior to upload to Heroku, in order to improve deployment rate and quality

# 2020-11-12 Virtual Meeting
**Location: Microsoft Teams Video Chat**  
**Start Time: 8:00 pm**  
**Duration: 2 hours 45 Minutes**  
**Attended By: All team members**  
* Discussion of proposed Lo Fi UI Designs
  * UI Designs can be found [here](CURRENTLofiDesign)
  * Base Design is what we are going off of
* Discussed migration from Rails 4 to Rails 5
  * Decided to move to Rails 5 to support ActionCable and more feature-filled libraries
  * This will be done on a feature branch to verify compatibility with existing components
  * Decided that members will all need to do research on ActionCable and websockets in general
    * [Action Cable Overview](https://guides.rubyonrails.org/action_cable_overview.html)
* Went through [PivotalTracker](https://www.pivotaltracker.com/n/projects/2474470) and re-evaluated user stories
  * Decided to move some stories that were less relevant to an MVP to the Icebox
  * Generated new user stories that can be found on [Pivotal](https://www.pivotaltracker.com/n/projects/2474470)
  * Begun adding items to next sprint and assigning tasks

# 2020-11-10 Virtual Meeting  
**Attended by all team members**
* Discussion of sprint 1 completion, failures, and ways to improve
	* More details in [Sprint 1 Summary](SPRINT1Summary)
* Worked together to finish final details of the sprint
* Discussed next steps for Sprint 2
	* Need to re-evaluate application by group story boarding and feature selection

# 2020-11-08 Virtual Meeting  
**Attended by all team members**
* Scrum Updates:
  * Austin
	* What was done?
		* Planning implementation of sessions
	* What impediments?
		* figuring out how creating and joining sessions will work for our use case  
	* What will be done?
		* continue planning and begin implementing creation of sessions  

   * Daniel
        * What was done?
	        * Looked into using GitHub's CI pipeline rather than Travis
        * What impediments?
	        * GitHub's built in CI might cost money  
        * What will be done?
	        * Meeting with Austin to work on using his available server(s)  

  * Gabriel & Danish (Pair Programming)
  	* What was done?
		* Edited pile object, created card object, added relationships between the two   
	* What impediments?
		* Hash to implement cards was not working smoothly; switched to cards being their own object 
	* What will be done?
		* Fix nil errors and create tests for create_pile and transfer_cards 
  * Kevin
  	* What was done?
		* read documentation and tested the ‘Devise’ gem on a local spike. Will be used to manage user account creation and login functionality 
	* What impediments?
		* Nothing extreme so far. Mainly figuring out how to test its components 
	* What will be done?
		* I will be looking to create tests and implement gem by next time 


# 2020-11-05 Virtual Meeting  
**Attended by all team members**
* Scrum Updates:
  * Austin
	* What was done?
		* Researching session management methods in rails and planning how we will implement session management  
	* What impediments?
		* figuring out how creating and joining sessions will work for our use case  
	* What will be done?
		* continue planning and begin implementing creation of sessions  

   * Daniel
        * What was done?
	        * Working on how to use Jenkins for our CI pipeline  
        * What impediments?
	        * Confusion about how Jenkins works and the best way for us to use it  
        * What will be done?
	        * Hopefully get Jenkins to run rspec and cucumber tests when there is a push to or accepted pull request in our repository  

  * Gabriel & Danish (Pair Programming)
  	* What was done?
		* Creation of pile object, migration for pile table in newly created database    
	* What impediments?
		* How to implement hash attribute for pile object, initial solution had dependency issue  
	* What will be done?
		* Successful implementation of hash attribute for piles object  
  * Kevin
  	* What was done?
		* Implementing creating a new account, tested basic login functionality, worked on authentication with a gem  
	* What impediments?
		* trying to understand what is required of us for authentication  
	* What will be done?
		* making sure creating account is air tight, solid solution  

# 2020-11-03 Virtual Team Meeting
**Attended by all team members**
* General Notes:
  * Remember to upgrade from ruby 2.4.4 to ruby 2.6.6 (Downgraded from homework 6)

* Scrum Updates:
  * Austin & Daniel (Pair Programming)
	* What was done?
		* Getting CI and infrastructure running
		* Integration with Pivotal
		* Little time on session management
		* Got pipeline to run RSpec and Cucumber
	* What impediments?
		* CI Issues
		* Daniel having research project taking time soon
	* What will be done?
		* Getting CI moved to Jenkins
		* Starting Session work
  * Gabriel & Danish (Pair Programming)
  	* What was done?
		* Outline for creating piles and transfering
		* Outline for extensible piles database structure
			* Complete pile table developed
	* What impediments?
		* Time to understand obtaining user metadata
	* What will be done?
		* Start developing pile migration and perhaps start transfer
  * Kevin
  	* What was done?
		* Prepared RSpec and Cucumber usage
		* Created base User and Login Session classes
		* Began work on User model testing
	* What impediments?
		* Time needed to understand authentication
	* What will be done?
		* Read about user account maintanence and authentication
	

# 2020-11-01 Virtual Team Meeting  
**Attended by Kevin, Austin, Daniel, Gabriel, and Danish** 
* Discussed consistent formatting standards  
* Discussed general iteration usage of Pivotal Tracker
* Discussed pipeline management tools  
* Discussed Git management   
  * Discussed and showcased use of branches and pull requests  
  * Decided to protect master branch for practicing
* Discussed CI Pipeline  
  * Decided on Travis CI
* Split User Stories
  * Roughly 4 points a person
  * 2 Groups of pair programming

# 2020-10-30 Client Meeting
**Attended by Kevin, Austin, Daniel, Gabriel, Danish, and Client (Prof. Hans Johnson)**
...


# 2020-10-30 Virtual Team Meeting   
**Attended by Kevin, Austin, Daniel, Gabriel, and Danish**  
* Planned initial set of user stories  
  * Created document containing all of the current known features  
  * Generated estimated point totals for each story  
  * Made plan for adding all of user stories to pivotal tracker   
  * Each story will be added to pivotal tracker by the 2020-11-01 meeting  
* Began discussion of development pipeline and operations  
  * Plan to come to meeting on 2020-11-01 with base ideas on how to organize project  
  * Plan to have base tutorial of several features of project management from those who specialize in those areas  
    * Git - Branching, Pull Requests, Issues, Linking to Pivotal  
    * CI - Testing Pipeline, Deployment Automation  
    * Plan to discuss formatting standards in 2020-11-01 meeting  


# 2020-10-29 Virtual Team Meeting

**Attended by Kevin, Austin, Daniel, Gabriel, and Danish**

* Discussed recurring meeting schedule for project
	* Meetings on Sunday and Thursday at 7:00 PM, and Tuesday at 7:30 PM
	* If anyone cannot meet at the time, they will send their answers to the 3 daily SCRUM questions.

* Project Summary:
	* Project name: Card Game Simulator
	* Discussed basics of how our application would look and work
	* More information on [Project Summary](ProjectSummary)

* Decided Danish would make initial Github commit
* Meeting after Quiz on Friday (10/30) to discuss User Stories
