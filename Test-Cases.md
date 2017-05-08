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

**Test Title:** User/moderator wants to tag his/her preexisted item.

**Purpose:** To test whether a user/moderator create tags for his/her preexisted item.

**Related Requirements:** Requirements 1.1.1.5.1.1, 1.1.1.5.1.2, 1.1.3.5, 1.2.1.2, 1.2.5.1

**Test Designed By:** Murat Toygar 

**Test Design Date:** 07/05/2017

**Test Executed By:** N/A 

**Test Execution Date:** N/A

**Pre-conditions:**

User/moderator should have an existing taggable item.

| Steps	| Test Steps  | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------ | ----------- | ------------ | ----------- | ----------- | ----------------- | ------------ |
1|View his/her preexisted item|A valid user with preexisted taggable item.| N/A | N/A | N/A | N/A|
2|Edit the post|A valid user with preexisted taggable item.|User can edit the post. | N/A | N/A | N/A|
3|Add a tag|tag= "chess"|The chess tag will be added among tags of the item. | N/A | N/A | N/A|
## Test Case ID: TC_3

**Test Priority:** High

**Module Name:** Tagging 

**Test Title:** User/moderator wants to tag the item while creating.

**Purpose:** To test whether a user/moderator can tag their item when the item creating.

**Related Requirements:** Requirements 1.1.1.5.1.1, 1.1.1.5.1.2, 1.1.3.5, 1.2.1.2, 1.2.5.1

**Test Designed By:** Murat Toygar 

**Test Design Date:** 07/05/2017

**Test Executed By:** N/A 

**Test Execution Date:** N/A

**Pre-conditions:**

A valid user/moderator.

| Steps	| Test Steps  | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------ | ----------- | ------------ | ----------- | ----------- | ----------------- | ------------ |
1|Click create new content button|| N/A | N/A | N/A | N/A|
2|Enter text for his/her content|content = "Is there anyone who can play chess at 9 pm, tonight?"| | N/A | N/A | N/A|
3|Add a tag to the content|tag= "chess"| | N/A | N/A | N/A|
4|Click share button|| The content is created with the tag chess.| N/A | N/A | N/A|

## Test Case ID: TC_4

**Test Priority:** High

**Module Name:** Sending Invitation to users.

**Test Title:** User/moderator wants to invite users who permit to take invitation.

**Purpose:** To test whether a user/moderator send invitations to users who permit to take invitation.

**Related Requirements:** Requirements 1.1.3.4, 1.1.3.6, 1.1.1.4.5

**Test Designed By:** Burak Tomruk

**Test Design Date:** 08/05/2017

**Test Executed By:** N/A

**Test Execution Date:** N/A

**Pre-conditions:**

User should be a member/attendee or be a moderator of the related group/event.

| Steps	| Test Steps  | Test Data | Expected Result | Actual Result | Status (Pass/Fail) | Notes |
| ------ | ----------- | ------------ | ----------- | ----------- | ----------------- | ------------ |
1|Click on the "Invite" button on the group/event page.|| User/moderator is directed to "Invite" window | N/A | N/A | N/A|
2|Type username to invite|username="Ahmet Demir"|typed username added to "Invite" window | N/A | N/A | N/A|
3|Click "Send Invitation" button||Invitation is sent to "Ahmet Demir". | N/A | N/A | N/A|

**Post-conditions:**

New users will be notified about the invitation.
