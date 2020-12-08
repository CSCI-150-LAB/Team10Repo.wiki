# Software Requirements Specification for Wellness Support Center


Prepared by <br>
Group Name: Healers (Team 10) <br>
Upkar Singh
109965602
upkarsingh@mail.fresnostate.edu <br>
Pranav Arora
110663117
pranavarora99@mail.fresnostate.edu <br>
Ben Corrales
11068948.
benten559@mail.fresnostate.edu <br>
Vraj Mistry
109951458
mistryvraj98@mail.fresnostate.edu <br>
Angel Valdez
109388402
angelv8@mail.fresnostate.edu

Instructor:
Dr. Alex Lui<br>
Course:
CSCI 150<br>
Lab Section:
Section 2 - Thursday (3:30 - 4:20PM)<br>
Teaching Assistant:
Joshly Johnson<br>

Contents
 
CONTENTS    II<br>
REVISIONS    II<br>
1    [Introduction]    <br>
1.1    Document Purpose    1<br>
1.2    Product Scope    1<br>
1.3    Intended Audience and Document Overview     <br>
1.4    Definitions, Acronyms, and Abbreviations    <br>
1.5    Document Conventions    <br>
1.6    References and Acknowledgments    <br>
2    OVERALL DESCRIPTION    <br>
2.1    Product Overview    <br>
2.2    Product Functionality    <br>
2.3    Design and Implementation Constraints    <br>
2.4    Assumptions and Dependencies    <br>
3    SPECIFIC REQUIREMENTS    <br>
3.1    External Interface Requirements    <br>
3.2    Functional Requirements    <br>
3.3    Use Case Model    <br>
4    OTHER NON-FUNCTIONAL REQUIREMENTS    <br>
4.1    Performance Requirements    <br>
4.2    Safety and Security Requirements    <br>
4.3    Software Quality Attributes    <br>
5    OTHER REQUIREMENTS    <br>
APPENDIX A – DATA DICTIONARY    <br>
APPENDIX B - GROUP LOG    <br>



Revisions
Version
Primary Author(s)
Description of Version
Date Completed
Draft Type and Number
Full Name
Information about the revision. This table does not need to be filled in whenever a document is touched, only when the version is being upgraded.
00/00/00


# Introduction
### Document Purpose:
Wellness Support Center (WSC) is a web application that allows its users to run features containing medical information resources 
<br>
### Product Scope

Many individuals initially experiencing changes in health are not always equipped with the knowledge of treatment pathways. The Wellness Support Center is a hub for health information resources. By utilizing the power of data science the WSC benefits individuals looking to facilitate some of the legwork within health care. It provides users with the functionality to diagnose symptoms and provides the resources to efficiently continue investigating health issues.

Each user has the ability to log in and is provided access to supervised learning models. The functionality of providing queries to our symptom classifier helps users identify unknown health issues. Our health clinic recommendation system allows for a pertinent professional to now be contacted for further consultation. Thus far these features should not be considered and are not substitute for professional advice.

<br>

### Intended Audience and Document Overview
This wiki works to cover the main perspective of the document i.e documentation. This documentation is focused on breaking the section down to better illustrate the purpose and functioning of the application. The requirements are considered in the beginning and then the steps are broken down to achieve the required application.



References and Acknowledgments
https://www.perforce.com/blog/alm/how-write-software-requirements-specification-srs-document
https://krazytech.com/projects/sample-software-requirements-specificationsrs-report-airline-database 
<br>

# 2 Overall Description
## 2.1 Product Overview

A unique approach to the interface between statistical classifiers, the founding idea of the Wellness Support Center is closely paralleled to the likes of WebMD. It stands to be a hub for various health-related information resources. This application however is self-contained and corresponds only to itself. The entirety of WSC as a web application consists of just three main components; a client, server, and database.


### 2.1.1 The Client
The client acts in the form of a dynamic web page. User experience and input are made more interactive through standard styling techniques. Once logged in, a user is given a selection of features in order to submit queries on existing supervised learning agents.
 
### 2.1.2 The Server
Interactions with a user are the largest task within WSC, for the purpose of dealing with serialized learning agents, the micro-framework Flask was chosen. Flask is responsible for handling all incoming requests between the client and the database and just to the client alone. This unique framework allowed the inclusion of many helpful libraries to facilitate workflow.

### 2.1.3 The Database
The current database utilizes the SQLite library for a lightweight yet effective SQL database. This is where user accounts are stored. The accompanying result vectors from model queries are also stored within different tables of the database with a user identifier as a key amongst tables.

## 2.2 Product Functionality 
The Wellness Support Center is a website that lets user:
Find nearby hospitals.
Check their symptoms for potential disease.
Use ML to identify any medicines if a user enters a picture of it.
Design and Implementation Constraints

# 3 Specific Requirements
## 3.1 External Interface Requirements
### 3.1.1 User Interfaces
Login/Sign-up page, feature selection page, feature input pages, result pages.

### ID: UIR1
Initial login/sign-up page:
Description: A user arriving at the hosted landing page will be prompted to sign up or use an existing log-in. <br>
Rationale: For the allowed use of model queries. <br>
Dependency: None
<br>

### ID:UIR2
Main page:
Description: Given a user has successfully logged in, they will be prompted to review previously administered outputs as well as select a feature to query. <br>
Rationale: For the user to select application functionalities. <br>
Dependency: UIR1
<br>

### ID:UIR3
Model page:
Description: Given a user selects a specific model to use, this provides them the appropriate input means and acts to display model output. <br>
Rationale: In order for the user to interact with models. <br>
Dependency: UIR2
<br> 

### ID:UIR4
Clinician Recommendation page:
Description: Given a user has recently or at one point successfully used the diagnosing feature, a doctor's office recommendation is displayed after. <br>
Rationale: For the user to have a start point in locating the appropriate clinician. <br>
Dependency: UIR3
<br>

### ID:UIR5
Overview page: 
Description: A summary of past recommendations and model results for user to reference <br>
Rationale: In order to retrieve past executed episodes <br>
Dependency: UIR4
<br>

## 3.2 Functional Requirements
### ID: FR1
User Registration
Description: Given a user has navigated to the landing page for the first time, they must create a user log-in. <br>
Rationale: For access to site login. <br>
Dependency: None
<br>

### ID: FR2
User Log-in
Description: Given a user has created a log-in, they must be provided input fields to be validated by database values <br>
Rationale: To receive access to application feature functionalities <br>
Dependency: FR1
<br>

### ID: FR3
Diagnosing Feature
Description: Users select from a range of possible symptoms. This information is then used to query a decision tree model. <br>
Rationale: In order for a user to receive medical information of possible disease <br>
Dependency: FR2
<br>

### ID: FR4
Pill Classification Feature
Description: Users may submit personal images of their own or found pills in order to receive information on their use and side effects. <br>
Rationale: In order for the user to identify medication <br>
Dependency: FR2
<br>

### ID: FR5
Clinician Recommendation
Description: Given users have successfully completed the Diagnosing Feature it will prompt a search for clinicians with the most skill relative to the prognosis given. <br>
Rationale: To find the next possible treatment pathway of a user <br>
Dependency: FR3
<br>
# 4. OTHER NON-Functional Requirements 
## 4.1 Performance Requirements 
This is a web application, so the requirement is a browser, preferably Google Chrome, because all the testing of the front-end was done on it. The IDE we used is Visual Studio Code. Software requirements are:
- Anaconda Navigator 
- Python 3.7
- Visual studio code
- SQLlite
<br>

## 4.2 Safety and Security Requirements
<br>
### NFR 2: Password must have at least 8 characters long with at least one uppercase letter, one lowercase letter, one number, and one unique symbol 

## 4.3    Software Quality Attributes   
<br>

### NFR 3: Symptom list presented as a scroll capable checkbox form

## 4.4 Operating System compatibility:

### NFR 2: Description: The application needs to be able to deploy to both Windows and MacOS. In order for the application to be available to users of both operating systems.



# Use Case Model
[[https://github.com/CSCI-150-LAB/Team10Repo/blob/master/Images/ucd.png]]

# Class Diagram
![](https://github.com/CSCI-150-LAB/Team10Repo/blob/master/wscClass.png)

# Sequence Diagrams
Machine Learning Model![](https://github.com/CSCI-150-LAB/Team10Repo/blob/master/mlSequence.png)

# Sequence Diagrams
Google Map API![[https://github.com/CSCI-150-LAB/Team10Repo/blob/master/Images/SD.png]]