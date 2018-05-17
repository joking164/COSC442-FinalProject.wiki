# Collin Woodruff 
# Nick Schleicher
# Andy Gonzalez-Campos
# Joseph King
#
# Free Colonization 
#
# Software Quality Assurance Plan
#
### Revision History 
| Revision #    | Revision Date | Description of Change            | Author |
| ------------- |:-------------:| --------------------------------:| ------:|
| 1             | 4/17/2018     | Metrics Report                   | Nick   |
| 2             | 4/24/2018     | Lower CC of direction change     | Nick   |
| 3             | 4/26/2018     | Got rid of all red flags but one | Collin |
| 4             | 4/30/2018     | More Reports                     | Collin |
| 5             | 5/7/2018      | Lint net.sf.freecol.server.ai    | Nick   |
| 6             | 5/7/2018      | UML Designs Added                | Andy   |
| 7             | 5/14/2018     | SpotBug Report                   | Andy   |
| 8             | 5/15/2018     | Upload source to sonarcloud.io   | Nick   |
| 9             | 5/16/2018     | Ant Build Report Added           | Collin |
| 10            | 5/16/2018     | Checkstyles Applied              | Joe    |
| 11            | 5/16/2018     | Sonarcloud.io test coverage      | Nick   |
| 12            | 5/16/2018     | Add javadocs                     | Nick   |
| 13            | 5/16/2018     | Add spaceship feature            | Nick   |

#
# Table of Contents
### 1. Introduction
### 2. Test Items
### 3. Features To Be Tested
### 4. Feature Not To Be Tested
### 5. Approach
### 6. Pass/Fail Criteria
### 7. Testing Processes
### 8. Environmental Requirements
### 9. Change Management Procedures
#
# 1. Introduction 
text
# 1.1 Objectives

The project at hand goes by the name FreeCol, (Free Colonization), which is an “a turn-based strategy game based on the old game Colonization, and similar to Civilization. The objective of the game is to create an independent nation.” In which the group will utilize several different sources, mostly found on the Eclipse Marketplace, in order to demonstrate development regarding the different objectives set at the beginning of the semester.
The main scope of the team was to analyze the foundation of the source code in order to rectify/modify/refactor any and all possible flaws identified through the use of several different tools. In order to achieve this, each member of the team decided to use two unique programming tools of their choosing. 
Among the selected tools utilized on Eclipse, we can highlight CodePro, EclEmma, Git, JUnit, UML Lab Modeling IDE, CodeCity Sonarlint, and  SpotBug. Each of this tools was used throughout the development time allotted and as such constant test was run in order to ensure that any changes made, were documented correctly and appropriately. This was how the team originally planned to work. 
The major milestones and activities are registered on page 2 of this document. In which a revision date, short description, and author are registered. There was no budget available during the development of the project. 
In order to achieve several of the milestones we reached, several minor mistakes almost became a necessity. The reason was inexperience, the majority of the team had never worked with a project as extensive and complex as this one. This generated confusion, stress, and frustration. In order to successfully use several of the tools we selected, we had to approach source files in an individual manner in order to avoid excessive overhead during compilation time.

# 1.2 Testing Strategy
The main approach to the project was focused on a package-analysis-level, this was selected in order to ensure it was possible to generate test results in a plausible compilation time, and also to avoid any sort excessive run-time during compilation, that eventually led to frozen screens, incomplete processes, and terminal crashes. 
Metric measurement and analysis regarding method’s complexity levels. In order to verify that complexity levels are within an acceptable range, several readings were performed utilizing different tools, such as CodePro and Clover (Discarded). The main idea was that after utilizing CodePro and discovering all red flags returned from the tool, they were to be fixed in order to ensure the complex level of the code does not generate alerts. Several follow-up check-ups were performed afterward in order to ensure no changes created more alerts.
There was also the creation of UML Diagrams for each class present in the project. The main idea behind this part of the analysis was to display the complexity of the project in regards to methods, classes, and design. However; due to the sheer size of the project, in addition to the lack of memory size / RAM it was impossible to generate a general UML diagram for the entire project. Due to this issue, it was decided that a singular file approach was a more appropriate solution. There was only one drawback, and that was that the tool used for the UML generations tends to modify the files in several instances, which by consequence made the project uncompilable. In order to avoid corrupting the main project, it was concluded that it was for the best of the team to keep that branch of the project separated.
A program similar to UML Design is CodeCity, it basically analyses the code at hand and displays it as an interactive, navigable 3D city. While the packages are displayed as the districts in which the buildings are located. Everything that is visible depicts a chosen software metric, as in the polymetric views of the code crawler.

# 1.3 Scope
Text 
# 1.4 Definitions and Acronyms

UML: Unified Modeling Language

IDE: Integrated Development Environment

RAM: Random Access Memory
 
#
# 2. Test Items
Text
# 2.1 Program Modules
Text
# 2.2 User Procedures
Text
# 
# 3. Features To Be Tested
Features that were tested include components such as the server, client, resources, utilities, and more. These features were either tested and changed directly like classes such as: PathNode.java and NameCache.java. Other testing involved using tools like CodePro, Find Bugs, Ant Build Reports, and more. However not everything was tested in these components. A more detailed list can be found below.

Server

    Controls
    Map Generating
    Artificial Intelligence
Client

    Controller
    Input
Resources

    Resource Mapping
Utilities

    Log Builder
    Random Choice
    Collection Utilities
Options

    Audio Mixer
    Language
    Lists
    Mods
    (More)Options
Sound

    Sound Player
Networking

    Messages
Models

    Abilities
    Building
    Colony
    Trade
    Colonize
    Disaster
    Equipment
    Founding Fathers
    Goods

(**NOTE** MANY OF THESE ARE GENERIC BECAUSE THIS IS A LARGE PROJECT AND NAMING NUMEROUS SPECIFICS WOULD MAKE THE LIST LONG AND UNREADABLE)


# 4. Features Not To Be Tested

There are a few features that remain untouched. Specifically from the source files there are aspects of the client feature that are untested, this includes: files from the control, gui, and networking aspects. The metaserver and tool features remained untested in the source files as well.
	In the build files the networking section of the client and server features again remains untouched as well as the metaserver. Testing was also not done on the logging feature.

# 5. Approach
The below testing methodologies specify how our game was tested to ensure quality while making modifications. The overall trend was to ensure that each phase of testing was completed prior to merging code into the master branch which is considered as our production ready code.
# 5.1 Component Testing
All unit tests are ran prior to committing through the ```ant testall``` command. All test cases must pass before merging to the master branch.
# 5.2 Integration Testing
Unit tests are ran in conjunction with each other to ensure that multiple components still work together.
# 5.3 Interface Testing
Manual testing was performed on different resolution sizes of the game prior to merging code into master branch.
# 5.4 Security Testing 
Security and vulnerabilities in the code have been noted and can be viewed on [sonarcloud.io](https://sonarcloud.io/component_measures?id=nickschleicher-github&metric=Security), these vulnerabilities are worked on being resolved.
# 5.5 Performance Testing
The game was played for a short period of time prior to merging into master to ensure no oddities in the code caused extended lag.
# 5.6 Regression Testing
The game was manual tested in areas that were touched by the modified code to ensure that no new bugs were introduced from the modifications.
# 5.7 Acceptance Testing
The game was manual tested prior to committing to master branch to ensure the core features of the game still worked.
# 5.8 Beta Testing 
No outside users have yet been chosen to test our game.
#
# 6. Pass/Fail Criteria
An item passed testing if the unit test(s) related to that item ran fully to success after modifying code around that item. If it did not run to success, that item failed testing.
# 6.1 Suspension Criteria
In the event that a bug (very high priority) related to an item prevents tests from being able to run, then all testing will be suspended. 
# 6.2 Resumption Criteria
When the bug which stopped testing has been resolved, testing will be resumed.
# 6.3 Approval Criteria
Test results will be approved if all test cases are ran and passed.
# 
# 7. Testing Process
Text
# 7.1 Test Deliverables
Text
# 7.2 Testing Tasks
Text
# 7.3 Responsibilities
Text
# 7.4 Resources
Text
# 7.5 Schedule
Text
#
# 8. Environmental Requirements
Text
# 8.1 Hardware
Text
# 8.2 Software
Text
# 8.3 Security
Text
# 8.4 Tools
Text
# 8.5 Risks and Assumptions
Text
# 
# 9. Change Management Procedures
After a tester has made the changes needed and pushes them to their GitHub branch. The tester would then create a pull request to the master branch. If the code has no conflicts and the code wasn’t broken by any changes then the branch will be merged with master. 
#
# 10. Sources
Text 