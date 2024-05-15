### Use Cases
1. Log In/Out
2. Upload  and Edit Content
3. Participate in Forum
4. View Real-Time Updates and Usage Statistics
5. Manage User Accounts and Permissions
6. Manage Content
7. Make and manage forum
8. search 
9. rating 
10. Write Comment



![image](https://github.com/mahmoudfiron/special-education-jerusalem/assets/119084999/09f22da9-38af-4bd9-b896-a820c5ac9e70)



### Use cases: templates
* Use Case: Log In/Out

Actors: Guides, Manager

Brief Description: Guides and managers authenticate themselves to access their respective functionalities within the system.

Preconditions: The user is at the login page.

Post conditions: The user is logged into the system (or logged out, if they were previously logged in).

basic Flow: User enters username and password, System validates credentials, System grants/denies access based on validation, User logs out by selecting log out option.

Alternate Flows: Incorrect credentials: User re-enters data or resets password.

Exception Flows : System cannot access the user database.


***


*  Use Case: Upload and Edit Content

Actor: Guides, mangers

Brief Description: Guides and managers upload educational content to designated areas of the website.

Preconditions: Guide\manager is logged in and has permissions to upload.

Post conditions: Content is available on the website.

Basic Flow: Guide\manager selects the upload option, Guide\manager  selects file to upload, System checks file for compliance with format and size, System uploads file to server, System displays success message.

Alternate Flows: File format/size not supported: Guide receives an error message and can choose another file.

Exception Flows : Upload fails due to server error.

***



* Use Case: Participate in Forum

Actors: (all actors) Guides, Teachers, managers

Description: actors participate in discussions in the forum by posting, responding to posts, or reading discussions.

Preconditions: Actor must be in the web or the system

Post conditions: Forum displays the new or updated posts.

Basic Flow: User navigates to the forum, User selects a topic or starts a new one, User writes a post or response and submits it, System updates the forum with the new content.

Alternate Flows: User edits or deletes their post.

Exception Flows : Forum is temporarily unavailable due to maintenance.


***


* Use Case: View Real-Time Updates and Usage Statistics

Actor: Manager

Description: Managers view real-time statistics related to website usage.

Preconditions: Manager is logged in.

Post conditions: Manager has accessed the required statistics.

Basic Flow: Manager navigates to the statistics dashboard, System displays various statistics such as user engagement, content popularity, etc.

Alternate Flows: Statistics are not updated due to a delay in data processing.

Exception Flows: System fails to retrieve data.


***



* Use Case: Manage User Accounts and Permissions

Actor: Manager

Description: Managers create, modify, and delete user accounts and set permissions for guides.

Preconditions: Manager is logged in with administrative rights.

Post conditions: User accounts are updated according to manager actions.

Basic Flow: Manager accesses the user management interface, Manager selects an action (create, modify, delete) regarding a user account, System updates the account as directed, System confirms the update to the manager.

Alternative Flows: Manager reverses a change.

Exception Flows: Database errors prevent account changes




***

*  Use Case: Manage Content

Actor: Manager

Description: Managers oversee all content posted by guides, modifying, or removing content as necessary.

Preconditions: Manager is logged in with content management rights.

Post conditions: Content across the site is accurate and appropriate.

Basic Flow: Manager reviews content posted by guides, Manager edits or removes content not meeting standards, System updates the changes, System logs the changes made by the manager.

Alternate Flows: Manager restores previously edited or removed content.

Exception flow: System fails to update content.




***

* Use Case: make and manage forum

Actor: Manager

Description: Managers oversee the forum to ensure discussions adhere to community guidelines and are constructive.

Preconditions: Manager is logged in.

Post conditions: Forum maintains a healthy and constructive environment.

Basic Flow: Manager reviews forum discussions, Manager moderates discussions by removing inappropriate posts or flagging them for review, System updates the forum based on manager actions.

Alternate Flows: Manager engages directly in discussions to provide guidance.

Exception Flows: System fails to moderate posts as directed.

***




* Use Case: Search
Actors: Guide, Teachers, manager

Description: Users search for specific content or topics within the website.

Preconditions: User is on the website with search functionality accessible.

Post conditions: Search results are displayed based on the query.

Basic Flow: User inputs search criteria into the search bar, System processes the search query, System retrieves and displays matching results, User views the results.

Alternate Flows: No results found: System displays a "no results" message.

Exception Flow: Search function is unavailable due to system maintenance.


***



* Use Case: Ratings

Actors: Teachers

Description: Actors check the ratings of specific content to gauge its quality and relevance.

Preconditions: Content with rating functionality is available.

Post conditions: User views the ratings of the content.

Basic Flow: User navigates to a content item, System displays the content along with its ratings, User reviews the ratings.

Alternate Flows: Content has no ratings: Display a message indicating there are no ratings yet.

Exception Flow: System fails to load ratings due to a technical issue.


***



* Use Case: Write Comment
Actors: Guide, Teachers, manager

Description: Users write and post comments on content to provide feedback or engage in discussions.

Preconditions: User is viewing content that allows comments.

Post conditions: Comment is posted and visible to other users.

Basic Flow: User selects the option to comment on a piece of content, User enters their comment in the provided text area, User submits the comment, System publishes the comment below the content.

Alternate Flows: User decides to cancel the comment before posting.

Exception Flow: Comment fails to post due to network issues.





