# Open Access Checker - Project Requirements
## Members: Akinfolarin Fifo, Kian Fay, Kathleen Jones, Nicholas Dempsey, James Deasley, Ziheng Ed Bai
## Client: Dr David Lewis

## 1.     Introduction
### 1.1.   Overview - Purpose of system [Kathleen]
This project is concerned with the development of a tool that will assist researchers and academics in categorising their work in terms of its Open Access status. A scholarly publication is considered Open Access if it is available to members of the public without a paid subscription to a journal or conference. The use of Open Access papers is largely unrestricted; papers can be referenced and reused, with appropriate acknowledgement, by other institutions, academics, and researchers.
In the scientific field there has been a recent push by several European funding groups and research agencies to advocate for Open Access. These groups came together as ‘cOAlition S’ and launched ‘Plan-S’, which mandates that researchers funded by the coalition publish their work in an Open Access repository. Many high-ranking publishers have enabled this plan by allowing publications to be made available Open Access, but the industry is in a period of transition.
Our client, Dr David Lewis, has requested a tool that takes in the bibliography of either an academic or a group of academics, and returns a valuable representation of the Open Access status of each publication in that bibliography. The provision of such a tool would provide clear information on the amount of publications available via Open Access, as well as valuable analytics on this information. Some insights could be provided by the tool could be an analysis of the change of percentage OA over time, or if the author has collaborated with international authors.

### 1.2.   Scope [Kathleen]
We have been asked by our client to create an interactive website that performs calls to an existing API and database to perform batch lookups on publications based on information provided by the user. The minimum deliverable of the project is the graphical representation of the OA status of each paper in the input bibliography. There currently exists a tool that does this job on a publisher-by-publisher basis but cannot perform any sort of batch job. 
As a stretch goal we hope to perform some sort of manipulation on the retrieved data to provide valuable insights into the degree that a bibliography is available OA, e.g. if it is fully OA or only in-part. The client also mentioned an analysis of the data over time, and a measurement of improvement by academics in their choice of publishers with respect to the publisher’s OA policy over a given interval. An increase in publications made available OA would indicate that the policy of Plan S has been successful. 

### 1.3.   Objectives and success criteria [Kian]
List of objectives:
A website which holds the Open Access Checker tool.
The tool accepts as input a batch of publications and processes it, grouping the publications by their publishing venue (journal, conference, a book…).
Accepts formats: bibtex, csv.
Outputs an analysis summarising the degree of Open Access permitted by the different venues, giving more weight to venues with more publications included in the batch.
This analysis should include venues which are already Open Access, those which will soon be Open Access, and those which won’t, where the relevant data is available.
It can also mark venues as uncertain regarding what the current situation is about Open Source.
Two modes of use: anonymous mode, and sign-in mode
Anonymous mode - No login required, and no copies of the batch of publications is kept (namely in some database in the back-end).
Sign-in mode - Sign-in is required, and the clients publication list is stored as versions.
This version history can be tracked, as well as the analysis of each version of a client’s batch.

### 1.4.   Definitions, abbreviations [ALL]
	OA - Open Access
	API – Application Programming Interface
	BibTeX - Reference management software, typically used with LaTeX
	ROR - Research Organization Registry
	ISSN - International Standard Serial Number
	ISBN - International Standard Book Number
    JCT - Journal Checker Tool API

### 1.5.   References [ALL]
Open Access: https://www.openaccessjournals.com, https://en.wikipedia.org/wiki/Open_access 

cOAlition S - https://www.coalition-s.org/

Plan S - https://www.coalition-s.org/why-plan-s/, https://libguides.tcd.ie/planS/publish

Journal Checker Tool - https://journalcheckertool.org/ , https://journalcheckertool.org/apidocs

## 2.     Current system - What they use now [Nick]
The current system is best described as simplistic. ‘Journal Checker Tool’ is the name of the website that is used to gather information on whether or not the journal that the user inputted is open access or not.The current workflow looks something like the following;

The user gets a list of the papers/journals that they would like to check, including the name of the journal (or the ISSN), the funder, and the name of the institution (or the ROR). 
They then proceed to manually input these details into the checker one by one.
The system cross-references a spreadsheet with the relevant information.
The user records the results of their findings manually. 

The ‘Journal Checker Tool’ website also provides an API for the data which is also very useful. The website allows you to send a get request for the open access status.


## 3.     Proposed System
### 3.1.   Overview [Kian]
The proposed system builds on top of existing software primarily by including and focussing on batch processing. But moreover, the use case of the system we are planning is significantly different from what JCT provides. Whereas JCT aims to inform the user on the state of OA for a single publication, our Open Access Checker Tool aims to be used continually and keep the client up to date on the state of all of their publications regarding OA. This is why this project has an additional focus on tracking the versions of batches of publications through time, as well as maintaining the analysis for each version (of course only for sign-in mode users).
The idea is that any one account can represent any entity with a list of publications (such as a single researcher, research group, etc.), and the user can look back and view each subsequent analysis in order. The stretch goals include more in depth analysis and visuals on the OA data at hand.

### 3.2.   Functional Requirements [Fola]
* Create a website to check a batch of publications rather than just a single one
* The website should allow users to receive information pertaining to their search query
* The website shall look at past performance and provide analytics into publishing habits
* The website shall allow give authors other information as well 

### 3.3.   Non-functional requirements [Fola]
* The website shall be maintainable. Our group shall develop by using a code standard
* The website shall be accessed at any time once its online
* The website shall make use the API provided
* The website shall include information on how the website can be used 
* The website shall be simple to use widely available on different browsers
* The clients shall be able to further improve or scale the website in the future

### 3.4.   System prototype (models) [Ed]
When the tool is launched, it will assess a body of text and determine if the text is open access or not by using the API offered at https://journalcheckertool.org/apidocs. You may search by journal name, funder, institution or directly drop files into the tool.

### 3.4.1.User interface mockups [Ed]

The user interface will consist of multiple dialog boxes the user can use to search their parameters. A large text box at the bottom to display search results and to report open access status of user searches. 


### 3.4.2.Use cases (including text narratives) [Nick]

Use-Case Name = User Login/Anonymous Mode

Primary Actor = User

Other Actor(s) = Our System

Description = The user will login with their account, or they will proceed in anonymous mode.

Entry Condition = The user searches for our website and clicks onto it.
The website is up and running as expected.

Trigger = The user has landed on our webpage.

Typical Course Of Events = The user searches for our website and clicks onto it.
They input their login information
Then, they click the login button.
The system proceeds to log in the user securely.

Alternate Course = The user searches for our website and clicks onto it.
They choose anonymous mode.
They then click the proceed button.
The system logs the user as anonymous.

Error Scenario = The user has incorrectly entered their login credentials. In which case they will be prompted to try again.
The website is down and the user cannot reach it.

Exit Condition = The user is logged in with their account or in anonymous mode.

***

Use-Case Name = Input Journals

Primary Actor = User

Other Actor(s) = Our System

Description = The user will input the journals, publisher, and funders that they would like to check the Open Access status of. 

Entry Condition = The user has their list of journals/institutions/funders that they would like to input into our system. The information may be in the form of a BibTex document.
The website is stable and running as expected.

Trigger = The user inputs the relevant information and clicks the arrow to proceed.

Typical Course Of Events = The user prepares their list of journals/institutions/funders that they would like to input into our system.
They input this information into our website.
They click the arrow to proceed with their request. 

Alternate Course = The user uses BibTex as a method of inputting the information.
They click the arrow to proceed with their request.

Error Scenario = The user inputs the information incorrectly. If it is possible for our system to spot this, an error message will appear.
The journal they are looking for is not in the database. The user will be notified.

Exit Condition = The user has submitted their request to our system.


***

Use-Case Name = Return Results

Primary Actor = Our System

Other Actor(s) = User

Description = Our system will run the search, using the API or a database, and return the relevant information. It will also provide insights and some graphical elements.

Entry Condition = The user has correctly inputted their information.
The website is up and running as expected.

Trigger = 
The user clicks the arrow to input their information and run the search.

Typical Course Of Events = The user submits their information to be checked.
The system queries the database or uses the API to retrieve the relevant information.
The information is returned in a neat and presentable way.
Insights and graphs show interesting information regarding the users results.

Error Scenario = 
The results are not what the user w

Exit Condition = 
The user has received the information that they requested.



### 3.4.3.Object model [James]
The following diagrams were created using templates from the online diagram software available at https://www.draw.io/.

### 3.4.4.Dynamic model [James]

