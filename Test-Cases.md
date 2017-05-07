## Test Case ID: TC_1

**Test Priority:** High

**Module Name:** Searching 

**Test Title:** Guest or user wants to search for an item.

**Purpose:** To test whether the advanced search works well.

**Related Requirements:** Requirements 1.1.1.7.1, 1.1.1.7.2, 1.1.2.2, 1.2.2.1 

**Test Designed By:** Gökçe Uludoğan 

**Test Design Date:** 06/05/2017

**Test Executed By:** N/A 

**Test Execution Date:** N/A

**Pre-conditions:**

Guest/User should be able to see the search bar on the page.

| Steps	| Test Steps  | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------ | ----------- | ------------ | ----------- | ----------- | ----------------- | ------------ |
| 1 | Find search box in page |  | | | | |
| 2 | Type keyword | keyword="badminton" |  | | | |
| 3 | Choose search by group and event options | search by group and event options selected| | | | |
| 4 | Choose search by tag option | search by tag option selected | | | | |
| 5 | Click 'Search' button | | Relevant search results and recommendations are displayed | | | |
## Test Case ID: TC_2

**Test Priority:** High

**Module Name:** Tagging 

**Test Title:** User or moderator wants to tag their item.

**Purpose:** To test whether a user or moderator create tags for their item.

**Related Requirements:** Requirements 1.1.1.5.1.1, 1.1.1.5.1.2, 1.1.3.5, 1.2.1.2, 1.2.5.1

**Test Designed By:** Murat Toygar 

**Test Design Date:** 06/05/2017

**Test Executed By:** N/A 

**Test Execution Date:** N/A

**Pre-conditions:**

User or moderator should have a taggable item.

| Steps	| Test Steps  | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------ | ----------- | ------------ | ----------- | ----------- | ----------------- | ------------ |
1|#1|A valid user| User can add tags while creating an item| N/A | N/A | N/A|
2|#2|A valid user with a taggable item| User can add tags the existing item| N/A | N/A | N/A|
3|#3|A valid moderator| Moderator can add tags the group| N/A | N/A | N/A|
4|#4|A set of items with multiple tags| Tags will have different and uniformly distributed colours| N/A | N/A | N/A|