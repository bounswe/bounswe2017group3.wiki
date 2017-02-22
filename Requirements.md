# Summary

<!-- 
    We should fill here with our project summary. 
    Ex.: This project is about creating a network for interest-based communities etc.
-->

# Background

<!--
    Background of our project will come here.
    Ex.: Answers of "What is the aim of this project?", "What is the scope of this project?" etc.
-->

# Glossary

<!-- 
    We should add here the descriptions of the keywords we use.
    Ex.:
      User: Anyone who uses the platform.
      Content: An article, an image or basically anything a user shares on the platform.
      ...
-->

# Requirements

## 1. Functional Requirements
### 1.1 User Requirements
  - **1.1.1 Sign up**
    - **1.1.1.1** User shall sign up by providing a unique username, email address and password to the system.
      - **1.1.1.1.1** User should verify their e-mail confirmation sent by the system.
      - **1.1.1.1.2** Password shall be at least 8 characters.
  - **1.1.2 Login**
    - **1.1.2.1** User shall enter their username and password to login to the system.
  - **1.1.3 Profile**
    - **1.1.3.1** User shall have a profile that includes user's information, interests etc.
    - **1.1.3.2** User should be able to edit their profiles.
    - **1.1.3.3** User should describe what information is visible to others.
  - **1.1.4 Contribution**
    - **1.1.4.1** Users should be able to create items of interest.
    - **1.1.4.2** Users should be able to create interest-specific groups and content.
      - **1.1.4.2.1** Content creators will be able to set privacy options. 
    - **1.1.4.3** Users should be able to subscribe items of interest.
    - **1.1.4.4** Users should be able to interact about items of interest.
    - **1.1.4.5** Users should be able to join interest-specific groups.
    - **1.1.4.6** Users should be able to follow other users (with their permission).
  - **1.1.5 Tagging**
    - **1.1.5.1** User shall be able to tag their contents.
      - **1.1.5.1.1** User shall be able to use an already existing tag or can create a new tag.
      - **1.1.5.1.2** User shall be able to add a tag to an existing content if it is permitted. 
    - **1.1.5.2** User shall be able to search content by using tags.
    - **1.1.5.3** User shall be able to provide semantic tags for community items.
  - **1.1.6 Ill Behavior**
    - **1.1.6.1** Moderator users shall be able to warn ill-behaving users.
    - **1.1.6.2** Moderator users shall be able to remove ill-behaving users (if the ill behavior persists).

### 1.2 System Requirements
  - **1.2.1 User Interface**
    - **1.2.1.1** The system shall be able to use some icons to demonstrate the privacy options for members who create interest-specific groups and content.
    - **1.2.1.2** The system shall be able to use random colours for tags to express the contents.
    - **1.2.1.3** The system shall be able to have a diagram that shows the most popular topics in the interest-specific groups.
  - **1.2.2 Search** 
    - **1.2.2.1** Members should be able to search tags, other members, groups and events.
  - **1.2.3 Content**
    - **1.2.3.1** Users should be able to freely create content. Members should be able to mark the content as disturbing and inappropriate and if it is, admins should be able to delete inappropriate content.
  - **1.2.4 Recommendation**
    - **1.2.4.1** The system should give recommendations about related content and persons of interest to the user.
      - **1.2.4.1.1** These recommendations should be based on the tags.
    - **1.2.4.2** The system shall retain the history so that previously active members can be located and their information can be used to recommend content to the currently active users.

  - **1.2.5 Tag Mapping Requirements**
    - **1.2.5.1** The system shall be able to allow the user to add semantic tags for community items.
    - **1.2.5.2** The system shall be able to make searches and recommendations by finding semantically-related tags.
    - **1.2.5.3** The system should be able to display the most popular tags of the day, of the week, and of the year.
    - **1.2.5.4** The system should be able to show the community items with similar tags in a special page when a tag clicking occurs. When the user clicks the tag of a group, the system shall list all groups which have similar tags. When the user clicks the tag of content, the system shall list all contents which have similar tags.
    - **1.2.5.5** The system shall be able to store the tag history of the user which contains both tags added by the user and tags followed by the user to make recommendations to the user.
    - **1.2.5.6** The system shall be able to store the tags of the community items.

## 2. Non-functional Requirements

### 2.1 Security
  - **2.1.1** The system shall guarantee the safety of all user credentials.

### 2.2 Performance

### 2.3 Reliability
  - **2.3.1** The content should be stored somewhere safe for access

### 2.4 Availability
  - **2.4.1** Web and mobile reachability for the members of a community
  - **2.4.2** The content is available for members, and the privacy options can be set

### 2.5 Maintainability
  - **2.5.1** The system shall have a base code of complexity lower than N^3.

### 2.6 Database
  - **2.6.1** The database system shall have administrators.
  - **2.6.2** Database tables should be consistent and simple.