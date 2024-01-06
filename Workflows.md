# Workflows

## Table of Contents
* [Github Contributions](https://github.com/Teicsoft/SpectacleCardGame/wiki/Workflows#github-contributions)
* [Quality and Testing](https://github.com/Teicsoft/SpectacleCardGame/wiki/Workflows/_edit#quality-and-testing)

***

<details><summary>

## Github Contributions

</summary>

How to change/add items to the main branch on Github
![gitArtboard 1](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/ac81dea8-3cbe-45d8-9053-363481923a8f)

1. Clone repository, make and checkout branch.
2. Make changes, commit the change to your branch. Repeat until feature completed
3. Changes might be made by others while you work on your feature. Merge the main branch into your branch and resolve any conflicts. 
4. When conflicts are cleared, make a pull request, explaining your changes. Post in discord that you are waiting for review. 
5. When your pull request is reviewed, check that there are no new conflicts since you posted your pull request. If nothing new, complete merge. 
6. Ensure main branch runs after merge, close your branch and pull request, then open a new branch for your next feature and repeat above.

</details>

***

<details><summary>

## Quality And Testing
</summary>

<details open><summary>

### Areas of testing

</summary>

#### Design: 
The idea of Quality Assurance (QA) here is to check things on a high level before any code is written. The goal here is to check that the functions and layout of the planned features make sense from a user perspective and stay in line with the game's vision. 

This is open for all members as it is mainly a group discussion. The functional checks here would include logic checks. Like checking that game cards don’t make people over-powered too easily, or that enemy health-pools make things unwinnable, but this also covers the likes of U.I. in menus, game play and much more.

#### Feature: 
Each feature card where the result is something executable, should have test cases linked to it which check the possible scenarios that can happen with that feature. 

Ideally, the tests should be written before or during development to confirm what is and is not in scope  When that feature passes testing it can be merged to the master branch once approved in review. (Continuous Integration)


#### Regression: 
We have a master branch with feature branches. When a feature is added to the master branch, as a system health check there should be a Regression test of the most common areas, as well as areas in which the newly added feature interacts with (eg. update to deck animation does not affect the maths of the shuffling mechanic)

* [Link to how to tag in GitHub](https://githowto.com/tagging_versions)


</details>

***

<details><summary>

### Test Case Format

</summary>

For ease, tests can be written in Google Sheets and the link is shared in the GitHub task. The format would be like this:

| Test Case Name | | | Has Been Tested |
|-|-|-|-|
| | Action 1 | Result 1 | YES/NO |
| | Action 2 | Result 2 | YES/NO |

</details>

***

<details><summary>

### Testing Process 

</summary>

With testing features and whole system checks, extra areas of checking include Exploratory tests and Bug Bashes.

#### Exploratory testing:
* In a time box going through the system and interacting in a way that will try to cause or highlight possible issues. 

#### Bug Bashes: 
* This is a group activity where in a time box, all parties use the system as intended. This can highlight issues across multiple devices and different actions. 

This boils down to a closed beta with the developers as the play community.

</details>

***

<details><summary>

### Bug reporting 

</summary>

* Going forward, it's best to have two terms. 

* When something goes wrong with a feature in development we call that an “Issue”, and a comment will be left on the card with details of the issue as well as a direct message to the developer dealing with the card. 

* For problems found on the master branch label them as  “Bugs”. For Bugs, a card should be created in GitHub with details and a @All message will be added to the general channel in Discord.


</details>

</details>