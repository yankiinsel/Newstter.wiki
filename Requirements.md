# SOFTWARE REQUIREMENT SPECIFICATION

***

# 1. INTRODUCTION
This is an automatised newsfeed combining both social media and other media agents, by searching trending twitter topics on the web for any news.

## 1.1 Purpose
There are several drawbacks for both social media and other media institutions. For social media, there is the probability of a post not being true. As for the latter, most news organizations are not neutral anymore. Thus the news we read can be biased from time to time. The purpose of the project is to eliminating all the drawbacks by uniting all the aspects. Agenda is chosen by the social media, trending topics, and any source of news covering that topic will show up. Readers are disposed to several sources, and will be able to analyze the news.

## 1.2 Scope
This is available worldwide, for all genders and ages. It is possible to search news for a local area, country or internationally.

## 1.3 Definitions, Acronyms, and Abbreviations
API: Application Programming Interface

***

# 2. THE GENERAL DESCRIPTION

## 2.1 Product Perspective
It is an open sourced web app, users will access to the features below:
* Select a region
* Select a trending topic
* Select the news source
* View the news

## 2.2 Product Functions
It is a website that will make news from all sources available to everyone according to trending social media topics.

## 2.3 User Characteristics
This website is for all ages and genders anywhere on the world. Some limitations to users are that they should be able to read English, have internet connection and a device that can open browsers.

## 2.4 Assumptions and Dependencies
This project is critically dependent on Twitter API, as it is built on it. Other services and APIs that are part of the project are replaceable. However, the performance might be affected due to using a service that is experiencing a temporary problem.

***

# 3. THE SPECIFIC REQUIREMENTS

## 3.1 Functional Requirements

### 3.1.1 Introduction
It should be able to complete each task - step by step - according to the users manuel navigation:

### 3.1.1.1 Show trending topics according to the region selected

### 3.1.1.2 Show available news related to the chosen topic upon click

### 3.1.1.3 Show news source page upon click on the news thumbnail.


### 3.1.2 DFD
### 3.1.2.1 Trending Topics and locations are available via Twitter Api.
### 3.1.2.2 The news web search api is triggered using the selected topic as the input.
### 3.1.2.3 The output is the news sources with descriptions.
### 3.1.2.4 It is possible to navigate to the original source page by clicking on the news.

### 3.1.3 Inputs
### 3.1.3.1 Users will only select the region (local or international) in order to see news topics.
### 3.1.3.2 Users shall select a topic to see the related news to that topic and then select the news source in order to view it.

### 3.1.4 Outputs
### 3.1.4.1 The trending topics will appear once the region is set.
### 3.1.4.2 Once clicked the available news sources is presented. 
### 3.1.4.3 Finally the specific news page will be the output.

### 3.1.5 Security Considerations
Users should be able to register and subscribe securely.

### 3.1.6 Error Recovery :
Users should be able to return to the last working page by hitting back button of the browser.

### 3.1.7 Response Time Consideration
As response time is also related to the network speed, it should be minimized by limiting incoming data size. Acceptable upper limit is 5seconds for a user with an average-slow internet in order to keep the readers interests alive.

### 3.1.8 Estimated volume of transactions
It is expected to receive 100clicks per day as it is launched. Server capacity should be improved based on customer retention rate.

### 3.1.9 Any assumptions made
It is assumed that the Twitter API will always remain functioning

### 3.1.10 Retention Period
Users are expected to return daily.

## 3.2 Performance Requirements
See 3.1.5.7

## 3.3 Design Constraints

### 3.3.1 Standards Compliance
Where some old browser versions not supporting some new design features, there should be a fallback version. 

### 3.3.2 Hardware Limitations
Readers should be able to read news from their browsers on their pcs, smart phones and tablets. Website should be available for all screen sizes.

***

# 4. APPENDIX A
