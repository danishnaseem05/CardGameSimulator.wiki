### Return [Home](Home)

### [Sprint 2 Website](https://g003-cardgamesim-sprint2.herokuapp.com/)

# Summary

* What Features were finished/unfinished
	* Base Gameboard UI: UI Layout and button structure done, still need to integrate with functionality
		* all done in React. Setup and ready to implement
		* Complete UI, no functionality. All presentation right now
	* Cucumber tests not done on UI display of piles
		* JS too difficult to work with directly on Cucumber
			* A lot of time went into researching and attempting to create these tests
			* Communicated difficulties to team, documented [here](https://github.com/UIOWAjohnsonhj/Team3_SELT2020/issues/41)
		* Functionality done, but testing not there
		* Not integrated with the base gameboard UI
		* Without gameboard integration, made a route to a different page on current Rooms page
			* Quick button on the Game Room page that allows access to the new features
	* Login features complete
		* Password now hidden
		* Invalid Credentials present reason for why it failed
	* Randomly Draw cards from the Deck implemented
	* See the number of cards in a Pile implemented
	* Validation on number of players in current session not implemented
		* Will need to work with Action Cable validation
* What Problems we encountered
	* Technical issues:
		* How JS connects with Rails?
		* Cucumber Web Drivers?
		* Cucumber testing JS?
	* Emphasize more: actually going through the details of what is being implemented 
		* More like a documentation overview or feature explanation.
	* PR reviews and Documentation need more planning
* What we will be doing better going forward
	* To deal with technical issues:
		* Will be using Github Issues to better track what problems people have
		* Easier to track technical issues and to keep a running list of bugs
	* Going into more detail on your work during the meetings. Template to follow:
		* what you did 
		* how you did it 
		* what will be affect
	* Pull Request:
		* need 2 or more reviewers for features, bug fixes only need 1
		* add more description to PRs. Tell us what the feature does and how things will change
	* During iteration meeting: we plan ahead who does what SCRUM and who does what documentation.

# Testing
### RSpec Coverage as provided by Simple Cov: 50%
Image of problematic code below:

![image](https://user-images.githubusercontent.com/22684486/99760831-4384ea80-2aba-11eb-8719-dd17df7a20c5.png)

### Cucumber Coverage as provided by Simple Cov: 49.65%
Image of problematic code below:

![image](https://user-images.githubusercontent.com/22684486/99762547-674a2f80-2abe-11eb-876e-5de616301d56.png)

* Tests will need to be added to Piles and Rooms for the next iteration. 
	* Potentially a designated user-story to improve on coverage
	* TDD should be followed when possible going forward, though this will be more difficult to accomplish

## Lofi-Designs/Page Designs
### [Current Lofi-Designs](CURRENTLofiDesign)

### Current Gameboard UI Design:
![image](https://user-images.githubusercontent.com/8636363/99758325-fce1c100-2ab6-11eb-8942-025ab89a4cee.png)

### Daniel and Danish's UI of Cards Shown:
![image](https://user-images.githubusercontent.com/22684486/99477423-18629580-2918-11eb-9545-8a49563e2942.png)
