# Functional Requirements

1. User Requirements
  1. Sign up
    1. User shall sign up by providing a unique username, email address and password to the system.
      1. User should verify their e-mail confirmation sent by the system.
      2. Password shall be at least 8 characters.
  2. Login 
    1. User shall enter their username and password to login to the system.
  3. Profile
  4. Contribution
  5. Tagging 
2. System Requirements
  1. User Interface
  2. Search 
  3. Content
  4. Recommendation
    1. The system should recommend related content and persons of interest.
    2. The system shall retain the history so that previously active members can be located and their information can be used.
3. Tag Mapping Requirements
  1. The system shall be able to allow the user to add semantic tags for community items.
  2. The system shall be able to make searches and recommendations by finding semantically-related tags.
  3. The system should be able to display the most popular tags of the day, of the week and of the year.
  4. The system should be able to show the community items with similar tags in a special page when a tag clicking occurs. When the user clicks the tag of a group, the system shall list all groups which have similar tags. When the user clicks the tag of a content, the system shall list all contents which have similar tags.
  5. The system shall be able to store the tag history of the user which contains both tags added by the user and tags followed by the user to make recommendations to the user.
  6. The system shall be able to store the tags of the community items.
4. Admin Requirements

# Non-functional Requirements

1. Security
2. Performance
3. Reliability
  1. The content should be stored somewhere safe for access
4. Availability
  1. Web and mobile reachability for the members of a community
  2. The content is available for members and the privacy options can be set
5. Maintainability
  1. The system shall have base code of complexity lower than N^3.
6. Database
  1. The database system shall have administators.
  2. Database tables should be consistent and simple.