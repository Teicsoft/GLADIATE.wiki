# Workflows

## Table of Contents
* [Github Contributions](https://github.com/Teicsoft/SpectacleCardGame/wiki/Workflows#github-contributions)
* [Quality and Testing](https://github.com/Teicsoft/SpectacleCardGame/wiki/Workflows/#quality-and-testing)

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

* This boils down to a closed beta with the developers as the play community.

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

***

<details><summary>

## Open Source / Closed Source

</Summary>

### This game is open source
The main repository is 100% open to the world, and anything added there will be visible to anyone who wants to look. Your current/future employer, your mother and even complete strangers. Keep that in mind as you work on this project. We are a group of friends working together, but this is a loosely professional environment.

With our open-source nature, you can use this as an item on your portfolio, and as proof of work well done. Of course that also means we are a bit open to plagiarism and being scraped. We are in the process of deciding on our license, which will set out fair rules for use of our software. This is about as secure as the open side of our project can realistically be. 

That said there may be assets we do not want available to the web as a whole, but do want to make use of in the final distribution of our game. For these, we will adopt a two repository system. 

#### Repositories:
* [Open Source: ](https://github.com/Teicsoft/SpectacleCardGame) 
* [Closed Source: ](https://github.com/Teicsoft/SpectacleCardGame-ClosedAssets) _(If you are not a member of the team this link won't work, sorry!)_

### Before uploading an asset, read this. 

**The Public Repository must be fully compilable at all times!**

This will be difficult to manage with files that may or may not be missing. Public cannot be dependent on private to run. 
If you are adding a file to the private repository, it is your job to make an equivalent "stub" in the public repo. 
No file should exist in private, without a placeholder in public. 

** Assets without placeholders will not be used in the game **

#### Some rules for asset file creation:
* File names must be the same
* Folder Structure must match between assets folder in public repo, and the private repo. 
* General file structure should be the same, it should have the same file type, image dimensions, etc. 
* The replacement should be appropriate to the games theme. An image shouldn't be replaced with a white box for example.
* Placeholders should be our files, or be files we have the right to use commercially. Don't use google images and nab the first result. 

### How does this work for Asset Creators. 

This will by it's nature mean git is a bit more complicated to use. You'll need to manage two repositories. 
_I'll put example images in from git-hub desktop in drop downs for reference_


#### Cloning both repositories. 


<details><summary>

1. Clone the public repository 

</summary>

![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/edeff3ca-6730-4094-a4e6-5080163f7f2c)
![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/978fdfa4-c0a2-41d2-ad2a-a8963fdde799)
![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/d00c65e0-b263-4501-96ea-c36ca484ba13)

</details>
<details><summary>

2. Clone the private repository 

</summary>


* Find the local folder on your file system that the public repo is stored on. 
* Clone the private repository into the folder assets\_closed_source_assets of the public repository. 

![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/25d93e35-4837-4392-a542-06a7f6922337)
![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/2c28d640-6707-4bfe-b748-824080f1a0c7)
![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/989c6fff-96f3-4dec-a0bc-6e0d38c5fb15)
![image](https://github.com/Teicsoft/SpectacleCardGame/assets/58735873/841dfd98-733c-49e9-b693-4871b77627cb)

</details>
<details><summary>

3. Adding an asset.

</summary>

* Make a branch of both repositories. 
* Add a file to the appropriate folder of the private repo
* Add a stub file to the equivalent folder within the assets folder of the public repo
* commit and push both repositories
* create a pull request into main for both repositories. 

</details>


### How Dev will work with this system:
* Developers need to do everything Asset Creators do to clone the repositories. 
* An asset retrieval method will need to be made. 
* If private assets are available, they'll be used first. We'll fallback to public repo. 
* Try to never hard code an asset like a texture or audio. 

### Other considerations:
* The main branch of the public repo is protected from direct merge. 
* This is not the case for the private repo. 
* Make sure to still use the same best practices and use pull requests and branches whenever you are merging to main. 
* Two repositories means we will need to be diligent to keep them in sync. 

</details>