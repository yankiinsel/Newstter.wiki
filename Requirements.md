# SOFTWARE REQUIREMENT SPECIFICATION (SRS)
# 1. INTRODUCTION
This is an automatised newsfeed combining both social media and other media agents, by searching trending twitter topics on the web for any news.
## 1.1 Purpose
There are several drawbacks for both social media and other media institutions. For social media, there is the probability of a post not being true. As for the latter, most news organizations are not neutral anymore. Thus the news we read can be biased from time to time. The purpose of the project is to eliminating all the drawbacks by uniting all the aspects. Agenda is chosen by the social media, trending topics, and any source of news covering that topic will show up. Readers are disposed to several sources, and will be able to analyze the news.
## 1.2 Scope
This is available worldwide, for all genders and ages. It is possible to search news for a local area, country or internationally.
## 1.3 Definitions, Acronyms, and Abbreviations
API:Application Programming Interface
## 1.4 References
# 2. THE GENERAL DESCRIPTION
## 2.1 Product Perspective
## 2.2 Product Functions
## 2.3 User Characteristics
## 2.4 Assumptions and Dependencies
# 3. THE SPECIFIC REQUIREMENTS
## 3.1 Functional Requirements
### 3.1.1 Introduction
### 3.1.2 DFD
Trending Topics and locations are available via Twitter Api. Then news web search api is triggered using the selected topic as the input. The output is the news sources with descriptions. It is possible to navigate to the original source page.
### 3.1.3 Inputs
Users will only select the region (local or international) in order to see news topics.
Users shall select a topic to see the related news to that topic and then select the news source in order to view it.
### 3.1.4 Outputs
The trending topics will appear once the region is set. Once clicked the available news sources is presented. Finally the specific news page will be the output.
### 3.1.5 Processing
### 3.1.5.1 Validations
### 3.1.5.2 Tolerance limits
### 3.1.5.3 Exception conditions
### 3.1.5.4 Security Considerations
Users should be able to register and subscribe securely.
### 3.1.5.5 Error Recovery :
Users should be able to return to the last working page by hitting back button of the browser.
### 3.1.5.6 External Interface /Dependencies on other functions
### 3.1.5.7 Response Time Consideration
As response time is also related to the network speed, it should be minimized by limiting incoming data size. Acceptable upper limit is 5seconds for a user with an average-slow internet in order to keep the readers interests alive.
### 3.1.5.8 Estimated volume of transactions
### 3.1.5.9 Any assumptions made
### 3.1.5.10 Retention Period
### 3.1.6 Special Note
## 3.2 Performance Requirements
## 3.3 Design Constraints
### 3.3.1 Standards Compliance
### 3.3.2 Hardware Limitations
Readers should be able to read news from their browsers on their pcs, smart phones and tablets. Where some old browser versions not supporting some new design features, there should be a fallback version. 
## 3.4 Attributes
## 3.5 External Interface Requirements
### 3.5.1 User Interfaces
### 3.5.2 Hardware Interfaces
### 3.5.3 Software Interfaces
### 3.5.4 Communications Interfaces
## 3.6 Other requirements
### 3.6.1 Other Requirement 1
### 3.6.2 Other Requirement 2
# 4. APPENDIX A - title
# 5. APPENDIX B - title
