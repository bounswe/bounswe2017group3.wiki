<!-- Use Case Diagram

Guest: Registration, Search
User: Log in, Search, Create a new item, Edit an item, Edit profile, change system preferences, view other users' profiles


-->


#Use Case 1

Actor: 
Guest 

Goal: 
Registration to the system

Precondition: 
none

Steps:

1. Guest enters the home page.

2. Guest clicks to the "Sign Up" button.

3. Guest fills out the registration form.

4. Guest recieves confirmation email.

5. Guest confirms their email adress.

Postcondition:
New account is created and registered to the system.

#Use case 2

Actors:
User

Goal:
To login.

Preconditions:
Being a user.

Steps:

1. User enters the home page.

2. User clicks to the login button.

3. User enters username or email adress and password.

Postcondition:
If username and password are correct, user logs in and is redirected to their home page. Otherwise, user is redirected back to login page and receives a warning message "Username or password is not valid.".

#Use Case 3

Actor:
User

Goal:
Create an event.

Precondition:
User shall log in.

Steps:

1. User clicks on "Create a new event" button.

2. User is directed to "New Event" page.

3. User fills out event information.

4. User sets privacy options.

5. User sends invitations.

Postcondition:
System creates this new event. If user doesn't choose a moderator, system appoints creator of the event as the moderator.

#Use Case 4

Actor:
User

Goal:
Create a group

Precondition:
User shall log in.

Steps:

1. User clicks on "Create a new group" button.

2. User is directed to "New Group" page.

3. User fills out group information.

4. User sets privacy options.

5. User sends invitations.

Postcondition:
System creates this new group. If user doesn't choose a moderator, system appoints creator of the group as the moderator.

#Use Case 5 

Actor:
User or Guest

Goal: 
Search an item

Precondition:
None

Steps:

1. Actor enters the home page.

2. Writes keyword in the search box.

3. Actor can click on the "Advanced Search" button to open the advanced search panel.

4. Actor can filter results in the advanced search panel.
<!-- 
Specify advanced search options. Event, group, tag, user ...
-->

5. Guests can only see the results whose privacy options are set to public.

6. Users can see the results of the groups and events which he or she is a member of, as well.
<!--
Specify item privacy options. Group, user, tag ...
-->

Postcondition:
If user makes an advanced search, system shows the filtered results. Keyword is added to the users search history. If guest makes a search, system shows the results.