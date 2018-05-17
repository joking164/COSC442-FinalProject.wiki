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

This project revolves around the game “Free Colonization,” also known as “FreeCol.” A turn based game where the main goal is to create an independent nation. The main goal of the project is to analyze, comprehend, modify, and ideally improve the general structure of the source code. In order to achieve this goal, the usage of different and unique Eclipse plug-ins was encouraged.

    Due to the variety of the plug-ins, two tools per team member were required. The ones encouraged the most, revolve around analyzing code complexity levels, bug identification, refactoring, and overall code quality improvement. The content delivered will consist of several reports, screenshots providing evidence, modified code, UML diagrams, and different elements present in the contents of the game.    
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

Due to the nature of the development process majority of the updates in the project were scheduled in order to ensure no unintended modifications occurred. The focus point of the project was located on the “main” branch of the repository, any and all new development occurred in new branches, and only when everyone was aware of any new upcoming information the merge was performed. Constant compiling/testing was performed in order to ensure FreeCol was still functional.
# 1.4 Definitions and Acronyms

UML: Unified Modeling Language

IDE: Integrated Development Environment

RAM: Random Access Memory
 
#
# 2. Test Items

In order to test the different elements of the project several different tools were required, Some of which we had previous experience with, and some that we had to select and familiarize ourselves with. Some of them were more useful than others. This due to the fact that some tools required large amounts of processing memory, in some instances we didn’t have enough; other tools produced too much overhead time, to the point that the Eclipse compiler crashed and the processes were never completed.

Some of the resources used are listed in section 10. With appropriate hyperlinks to their respective websites. The installations were performed as indicated in their respective websites, however in some instances, such as X-Ray installation was impossible due to the fact that Eclipse didn’t recognize the respective files any longer.
# 2.1 Program Modules

The modules were kept to package size in order to ensure the completeness of each analysis performed, avoid excess time overhead during analysis, and prevent any data corruption from happening. The distribution of the task during this projects was more general, as in everyone took care of their respective tools using the entire code that composes the project.
# 2.2 User Procedures

In order to ensure that all testing and documentation was documented correctly, everyone performed their test several times on their local repositories, in order to ensure the results were consistent a few time before and after making any modifications to the source code.
    In order to ensure all tests were performed correctly, everyone made sure to follow recommended procedures found in the plug-ins descriptions, details, manuals (for those that had one). Also when documenting changes on the repository everyone made sure to keep up with the newest version of the “master” branch and performed any new thing with the “new” code available.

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
For each test report generated we make sure that all the packages are covered in the test report and that the data we receive is useful to us. We research the report generating tools thoroughly and once we decide which one to use we use it. We have to make sure that the data from these tools aren’t redundant or useless so sometimes even after selecting a tool the data received we might have already generated in another report so another tool would need to be selected for use.
# 7.1 Test Deliverables
The deliverables from the testing process was an assortment of different reports that we used to analyze the code. The reports that we generated were: 
* CodePro Audit Report
* CodePro Dependency Report
* Ant Build Report
* UML Report
* Sonar Cloud Report 
* CodeCity Report<br/><br/>
These reports helped us to analyze and understand the code more and how the code was working. 
# 7.2 Testing Tasks
Analyzing the code is an important step when it comes to writing test cases. We need to learn as much as we can about the program so that we know how it works and know how to fix the bugs efficiently and without causing any other bugs in the process. First we researched different tools that could help us learn as much as we can about the code. Then we decided which tools we would use based on how useful the data it provided us with was and how easy it was to use. After selecting which tools we would use to analyze the code we had to read the documentation so we knew how to use the tool. Then we used the tool and generated a report from the data the tool provided us and saved it in our repository. This required strong analytic skills to identify which tools would provide us with good data and which ones would provide us with redundant or hard to read data. 
# 7.3 Responsibilities
One of the developers on our team was in charge of creating the additional feature since he had some good ideas about what he was going to do and how he was going to do it. That left the rest of us to generate reports and analyze the code. The responsibilities of each of us left is to find the best tools to use that could provide us with as much information about the code as possible without having to jump through multiple hoops to use the tool. Each of us provided valuable reports to the repository in which by the end we were able to tell what each class was doing and how it was working with the rest of the code. Unfortunately, we ran out of time before we could really start testing the product since the program was so large. 
# 7.4 Resources
One developer will be assigned to work on the feature while the other three developers will be in charge of analyzing the code and generating reports. We will be using various different tools that we are able to find on the internet that will provide useful data. Other resources include people that we know that have experience testing or forums highlighting good tools to use to give us a good idea of which tools are best. 
# 7.5 Schedule
First the developer should research what tool they are thinking of using. Once a decision is made, further research should be conducted in order to be sure that is the tool that would be best. Once the best tool is determined the developer should then read the documentation to learn more about the tool and how to use it. Then the tool should be used on the program and after the tool is finished executing or all the steps have been complete a report should be generated. This process could take anywhere from 1-2 weeks per tool to be sure the analysis of the code is of a high quality. 
#
# 8. Environmental Requirements
Testing should be done in an IDE of your choice as long as you have the Java Development Kit installed on your device. We will also be using Slack to communicate so downloading that application is required as well. The specific hardware being used is different for every tester and as long as the device is able to install Slack, the JDK, and an IDE for development then the device is sufficient for use. Everyone should keep their passwords secure to keep any outsiders from publishing code to our code repository. There are a number of tools online that should be used to provide the most thorough testing of the software in the time provided to us.
# 8.1 Hardware
The hardware needed is any computer with at least 8GB of RAM to run the tests quickly and efficiently. Any standard modem/router will be sufficient as long as it is able to provide a stable internet connection.
# 8.2 Software
Any operating is sufficient for use as long as the Java Development Kit (JDK) is installed. Git should also be installed in order to publish code and changes to the code base. The IDE of your choice (NetBeans, Eclipse, JetBrains, etc.)  is also required in order to manipulate the code and run the test cases. Downloading Slack is required since this will be our means of communication. 
# 8.3 Security
Testers should not be sharing their password information with anyone in an effort to protect the repository from being altered by any external user. 
# 8.4 Tools
As a team we decided to analyze the code deeply to figure out what is going wrong and ways that we could fix the code. We also didn’t want to break the entire program and sometimes didn’t understand what our changes could cause so we were very hesitant to change anything if we didn’t first know what it was doing. To analyze and learn more about the code we used the following tools: 
* CodePro - used to analyze and audit the code to find errors and other potentially harmful bugs in the code.  
* EclEmma - used to analyze the coverage of the existing test cases and of any test cases produced.
* Git - used to push and pull code to and from our code repository
* JUnit - used to test the test cases in the project 
* UML Lab Modeling IDE - used to create a UML diagram that could display how the classes are working together and the code’s hierarchy. 
* CodeCity - used to analyze the code and find any problems and bugs in the code that should be fixed.
* Sonarlint - used to analyze the code and provide us with useful information about the code including code coverage, bugs, and vulnerabilities. 
* SpotBug - used to analyze the code and find any bugs in the code that need to be fixed.<br/><br/>
All of these tools would require one to have a basic understanding of what they do which could easily be obtained by reading about the tool in their published documentation. All these tools provided useful information into what needs to be fixed in the code and ways to improve the code as well. 
# 8.5 Risks and Assumptions
There are hundreds of different tools we could have used to analyze our code but our main setback was the fact that nobody had any previous experience working on this project before and with a project of this size if you don’t understand what the code is doing then any changes being made would most likely be redundant or a further setback. With the time that we had we did our best to find as many bugs as possible and to understand the code so that when we made any changes we didn’t introduce more bugs than we killed in the process. A codebase this large would take much longer than two months to analyze but unfortunately that is all the time we had. The documentation for the project was thorough which helped us to understand the code more but with a project of this size it’s going to take more than reading the documentation to understand. What we did to overcome these obstacles is that we generated many different reports so that we could understand the code better and see where the bugs are. After we do this we are going to carefully change the bugs so that we don’t break any other parts of the project or introduce more bugs as a direct effect of the change.  
# 
# 9. Change Management Procedures
After a tester has made the changes needed and pushes them to their GitHub branch. The tester would then create a pull request to the master branch. If the code has no conflicts and the code wasn’t broken by any changes then the branch will be merged with master. 
#
# 10. Sources
http://www.freecol.org/
https://wettel.github.io/codecity.html
https://marketplace.eclipse.org/content/x-ray-software-visualization
https://marketplace.eclipse.org/content/checkstyle-plug
