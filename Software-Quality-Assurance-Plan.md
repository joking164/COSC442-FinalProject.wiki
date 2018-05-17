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
Text
# 1.1 Objectives
Text
# 1.2 Testing Strategy
Text
# 1.3 Scope
Text 
# 1.4 Definitions and Acronyms
Text 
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
Text 
#
# 5. Approach
Text
# 5.1 Component Testing
Text
# 5.2 Integration Testing
Text
# 5.3 Interface Testing
Text
# 5.4 Security Testing 
Text
# 5.5 Performance Testing
Text
# 5.6 Regression Testing
Text
# 5.7 Acceptance Testing
Text
# 5.8 Beta Testing 
Text
#
# 6. Pass/Fail Criteria
Text
# 6.1 Suspension Criteria
Text
# 6.2 Resumption Criteria
Text
# 6.3 Approval Criteria
Text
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