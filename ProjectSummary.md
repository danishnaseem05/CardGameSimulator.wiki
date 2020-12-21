### Return [Home](Home)

### [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474470)

### [Final Product](https://g003-cardgamesim-sprint3.herokuapp.com/)

# Project Summary

## Overview

### Background

In these difficult times of a Global Pandemic, people are having difficulties staying connected to their family and friends. Particularly, our customers use to enjoy playing card games with their family face-to-face. Our job is to develop an web-based interface for facilitating card games. The interface is meant to be as rule-free as possible in order to allow users to play whatever they please.

### Features

CardGameSim, a SaaS app, provides users with an interface to play an assortment of card games. The interface itself will provide a standard 52 deck of cards and methods required to use them. Piles will be per game session and generated with the session, where each session will use 1 pile for each player hand, 1 pile for the draw/deck, 1 pile for discard, and 10 public piles on the "table". Users will transfer cards by clicking on 1 card in their hand or an accessible pile and then clicking on where the card should go next. Users can interact with the draw pile specially by specifying how many cards they wish to draw, and can reset the game in order to return all cards to the draw pile. When a number of cards to draw from the deck is specified, it is first confirmed that there are at least that many cards actually in the deck to draw. If not, the player is informed that there aren't enough cads in the deck. If there are enough cards in the deck, then a random generator generates an integer between 0 and number of cards in deck, and randomly draws cards from the deck at the index that corresponds to the random number generated. The process of drawing a card consists simply of adding that card to the deck through it's belongs_to relationship: deck.cards << card. This is analogous to how cards are transferred to and from other piles, and for both processes the card count is updated during each.

Players will only be able to view face-up cards. This includes cards in their hand, cards in another player's hand that is face-up, and cards in a public pile that are face up.

Players will be able to create Lobbies or Sessions, or they will be able to find each other's session by a session code provided by the session owner. The session owner can set a maximum player limit, but there will be an upper limit on players per session, around 6 players. If a player tries to join a full session, they will be informed that the session is full and be redirected to the dashboard.

Players will only be capable of playing a game when they create an account. Accounts will require a username, email, and password, and login will be done with the email and password.

## Technical Description

### Process

We here at Team 3 develop our applications openly and with the help of Agile methods. We use a [Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474470) to maintain our current feature progress, and we document all of our correspondence on this Github Wiki. We hold Sprints that last ~10 days in length, and do pair programming whenever possible.

For Git practices, we have locked our master branch and will only allow Pull Requests to update it. Pull requests must run and pass all developed tests and must be approved before merging. Develop tests are run through a Continuous Integration pipeline developed by Austin Strom and Daniel Kelly.

### Front-End

Our front-end uses a mix of HTML, JS, and CSS to render each page. For our game room, we use a large mixture of HTML and JS to maintain the page as a Single-Page-App style (the page does not reload on requests). Action Cable is used in game rooms to dynamically keep all users up-to-date with any changes to piles used within the game room.

Current Developed Game Room UI Interface looks as such:

![image](https://user-images.githubusercontent.com/8636363/99758325-fce1c100-2ab6-11eb-8942-025ab89a4cee.png)


We originally used the React Framework to maintain this page's SPA style, but it proved too unruly alongside Rails ERB functionality and too confusing for some members. When we did attempt to integrate with React, we utilized React On Rails to facilitate the communication between the two frameworks. Webpacker and babel are being used to compile the code at runtime in the development and test environments and injecting the compiled into the HTML. In the production environment, we use precompiling for fast performance. Webpacker is still used in place of the original Sprocket to compile the asset pipeline, so it's explanation will be left alone.

### Back-End

The back-end is written with separation of components. Controllers control the interface between views and the models; models control the interactions with the database and datastructures; channels control the interactions of Action Cable in the server and the view; jobs manage any queued tasks that need to be performed asynchronously.

Our application server uses Puma, which allows for multi-threading and easy configuration of it. This is required to use Action Cable correctly, as WEBrick is only single-threaded. Alongside this for Action Cable, the production application uses a Redis To Go subscription adapter for handling the websockets on Heroku.

#### Controllers:
* Piles: Deals with all interactions with piles, such as transfer of cards between piles and display of certain piles.
	* Can create piles after room generation
	* Can pull specific piles for usage in rooms
	* Can draw random number of cards from deck
	* Can transfer specific cards between piles
* Rooms: Controls the general room interactions, such as room creation and loading.
	* Can generate new game room with static piles, such as the deck and discard pile
	* Can allow non-creator users to join the creator's game using a room code
	* Show function provides the majority of primary game room information
* User Sessions: Controls whether users are considered "logged in" or not.
	* Can manage secure logins with encrypted passwords
	* Logins are encrypted using the Bcrypt gem and authentication is done with session tokens and encrypted cookies
	* Can log users out
* Users: Controls creation of new accounts for users.
	* Can manage new account creation and routing

#### Models:

Many models will be discussed within the **Database** section when talking about their schemas. Here, we will discuss any model with validations or external capabilities.
* Pile
	* On updates, Piles will queue a LobbyUpdate job to generate an Action Cable broadcast. This broadcast will go to the game room tied to the room_id.
* Room
	* On creation, room generates a secure, random code number to allow other players to join.	
* User
	* On creation, user accounts must pass validations such as having a secure password (7-20 alpha-numeric characters, with at least 1 letter and 1 number), have a valid, unique email, have a unique username, and must confirm both their email and password.
	* Generates a random session token to manage which user is logged in

#### Channels:
* Lobby:
	* managements Action Cable connection to specific game rooms.
	* can generate message when someone joins game
	* can generate message when someone leave game
	* tied to Javascript within assets/javascript/channels/lobby.js
	
#### Jobs:
* LobbyUpdate:
	* sends a broadcast to a given game room that some pile has changed. This message will be used client-side to generate a new HTTP request to obtain the new pile

### Database

The application uses a SQLite3 database for development and testing, and a PostgreSQL database for production/heroku.

_Current model schemas used within the database_

Cards:
* Cards are used to represent individual cards of a deck/pile. Cards use the following columns:
	* id: auto-incremented unique id for each card
	* name: non-unique name for the card, such as Ace of Spades
	* pile_id: pile to which the card belongs
	* unicode_value: unicode used to represent the card in HTML. Only shown if the card is within a public pile or the hand pile of the creator, otherwise presented as back of card
	* suit: suit of the card (Spades, Hearts, Clubs, and Diamonds)
	* rank: rank of the card (Ace, 2, 3, ..., Queen, King)


Piles:
* Piles are used to represent groups of cards and permissions of the groups. Piles use the following columns:
	* id: auto-incremented unique id for each pile
	* name: non-unique name for the pile, such as Deck
	* creator: name of the User or Game Room that owns the piles
	* private_pile: boolean of whether the pile is public or private
	* card_count: number of cards committed to the pile
	* room_id: room that the pile belongs to
	
Rooms:
* Rooms represent the game room that players connect to. Rooms use the following columns:
	* id: auto-incremented unique id for each room
	* name: non-unique name for the room that the creator chooses
	* create_at: date of created time
	* updated_at: date of last update on room's information
	* max_players: number of players allowed within the game
	* game_type: user-defined expected game type
	* room_code: join code for others to enter the game room


Users:
* Users represent the actual user accounts for each player. Players use the following columns:
	* id: auto-incremented unique id for each user
	* user_id: unique username the the player may choose on creation
	* email: unique email account that the user will primarily use for login
	* password_digest: encrypted password used for login
	* session_token: current session token of the user. Tracks whether the user is logged in or not
	* create_at: date of created time
	* updated_at: date of last update on user's information
	* room_id: last room the player connected to. Used to maintain number of connected players in any game


### Testing

We use the testing frameworks RSpec for functional testing and Cucumber+Capybara for behavior testing. There are also some Javascript tests written with Jasmine, and all Action Cable oriented tests are written with MiniTest (framework included with Rails). Tests are made and updated alongside code, and all new features must pass regression testing to be merged with master.

Spike branches are sometimes used to look into feature prior to implementation. Tests are not developed during these branches.

#### RSpec

RSpec is used to test all back-end code, such as controller and models. Tests are written to test functionality of 1 specific file of code; for example, `user_controller_spec.rb` will only test code within `user_controller.rb`. All code that references the model will be stubbed out with static results. This way tests are written to be insulated from implementation outside the view of the test. Whether the model returns the correct information is the purpose of `user_spec.rb`.

#### MiniTest

Due to an issue with RSpec and Action Cable testing, tests for all Action Cable actions - and any back-end code that uses Action Cable directly - is written within the MiniTest framework. Due to the simplicity of Action Cable's implementation, the tests similarly show simplicity in tests.

#### Cucumber

Cucumber tests were written to test the behavior of basic HTML pages and basic routes. It does not cover any routes or functions that involve Javascript or AJAX, as the Capybara Javascript drivers do not run without browser drivers. This complicates the CI runner and setup within the WSL environment, and so it was left out. Thus, all Cucumber tests will only work for functionality that can be done entirely within HTML and route requests.

#### Jasmine

Jasmine has been included to cover Javascript functionality that Cucumber cannot reach. Jasmine tests work to cover all bases of any JS function, such as management of popups and AJAX requests. Due to how new Jasmine is to the project, this will no doubt provide the least coverage of the testing frameworks.
