### Return [Home](Home)

### [Sprint 1 Website](https://g003-cardgamesim-sprint1.herokuapp.com/)

# Summary

* What Features were finished/unfinished
	* Implemented Register, login
	* Implemented Create a game session, join specific session, but not deployed due to Heroku error
		* Specifically, the ActionCable was not deployed, but room creation and joining was
	* Implemented create Auto CI
	* Implemented create pile, done with Transfer card
	* All features were implemented in basic functionality and work in local environment
	* Issues were found in deployment on production
	* While "implemented", we do feel the desire to continue polishing or extending
		* This would likely be an new user story on the specific feature extension
* What Problems we encountered
	* Issues with integration for getting features put together
	* Feeling disconnected from other's progress
	* Not enough storyboarding
	* Testing frameworks not working as intended
* What we will be doing better going forward
	* Need to clarify that the teams responsible for features need to integrate with other functions
	* Making a plan with others on how to integrate functions
	* Maybe a quick demo if possible during a SCRUM meeting. This will help with progress and integration **if needed**.
		* The Creators of the feature should explain how their feature works in the integration meeting
	* **Make storyboards for next SCRUM. What is our picture of the UI**
		* Better late than never
		* This will help us make the next iterations for the next story
	* "Spring cleaning" of features prior to moving forward to next iteration
	* Talk to each other more during in-between times
	* Set a clear time that merges must be in by. We must have all "complete" featured up for pull request before a specific time in order to deploy at a reasonable time.

# Testing
* Test Coverage as provided by Simple Cov: 64.06%
* All tests were written using RSpec and Cucumber
	* Tests developed in RSpec are made to test single files within the app. This means that, for example, controller tests only run the controller methods and model tests only run the model methods.
	* Tests written in Cucumber/Capybara are to test button, form, and URL pathing of each.

## Lofi-Designs
### Login
![Login](https://user-images.githubusercontent.com/22684486/98750155-d28b5780-2382-11eb-8798-fffdcde126d7.JPG)
### Signup
![Signup](https://user-images.githubusercontent.com/22684486/98750160-d5864800-2382-11eb-8aee-2c8586c3437d.JPG)

