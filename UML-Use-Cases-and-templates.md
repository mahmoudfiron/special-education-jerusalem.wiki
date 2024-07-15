### Use Cases
1. Log In/Out
2. Upload Content
3. Rate the organization.
4. Like / Dislike post.
5. Contact.
6. Edit Content
7. Delete Content
8. search 




![image](https://github.com/user-attachments/assets/3991dcbf-d7ef-4a74-ba9a-82d537703501)


### Use cases: templates

Use Case: Log In/Out
Actors: Guides, users

Brief Description: Guides authenticate themselves to access their respective functionalities within the system.

Preconditions: The user is at the login page.

Postconditions: The user is logged into the system (or logged out, if they were previously logged in).

Basic Flow:

User enters username and password.
System validates credentials.
System grants/denies access based on validation.
User logs out by selecting log out option.
Alternate Flows:

Incorrect credentials: User re-enters data or resets password.
Exception Flows:

System cannot access the user database.


***


*  Use Case: Upload Content
Actors: Guides

Brief Description: Guides upload educational content to designated areas of the website.

Preconditions: Guide is logged in and has permissions to upload.

Postconditions: Content is available on the website.

Basic Flow:

Guide selects the upload option.
Guide selects file to upload.
System checks file for compliance with format and size.
System uploads file to server.
System displays success message.
Alternate Flows:

File format/size not supported: Guide receives an error message and can choose another file.
Exception Flows:

Upload fails due to server error.

***
Use Case: Rate the Organization
Actors: Users

Brief Description: Guides provide ratings for the organization based on their experiences.

Preconditions: Guide is logged in.

Postconditions: The rating is recorded and reflected in the organization's overall rating.

Basic Flow:

Guide navigates to the rating section.
Guide selects a rating value.
Guide submits the rating.
System updates the organization's rating.
Alternate Flows:

Guide changes the rating: Guide can update their rating.
Exception Flows:

System fails to record the rating due to a technical issue.




***
Use Case: Like/Dislike Post
Actors: Guides, Users

Brief Description: Guides and users like or dislike posts on the website.

Preconditions: User is viewing a post.

Postconditions: The like or dislike is recorded and reflected on the post.

Basic Flow:

User views a post.
User selects the like or dislike button.
System updates the like/dislike count on the post.
Alternate Flows:

User changes their mind: User can toggle their like/dislike.
Exception Flows:

System fails to update the like/dislike count due to a technical issue.




***

Use Case: Contact
Actors: Users

Brief Description: Guides and users can contact the organization for support or inquiries.

Preconditions: User is on the contact page.

Postconditions: The message is sent to the organization.

Basic Flow:

User navigates to the contact page.
User fills out the contact form.
User submits the form.
System sends the message to the organization.
Alternate Flows:

User cancels the message: User can choose not to send the message.
Exception Flows:

System fails to send the message due to a technical issue.




***
Use Case: Edit Content
Actors: Guides

Brief Description: Guides edit existing educational content on the website.

Preconditions: Guide is logged in and has permissions to edit content.

Postconditions: The edited content is updated on the website.

Basic Flow:

Guide navigates to the content they wish to edit.
Guide selects the edit option.
Guide makes changes to the content.
Guide saves the changes.
System updates the content and displays a success message.
Alternate Flows:

Guide cancels the edit: Guide can choose not to save the changes.
Exception Flows:

System fails to save the changes due to a technical issue.





***

Use Case: Delete Content
Actors: Guides

Brief Description: Guides delete existing educational content from the website.

Preconditions: Guide is logged in and has permissions to delete content.

Postconditions: The content is removed from the website.

Basic Flow:

Guide navigates to the content they wish to delete.
Guide selects the delete option.
System prompts for confirmation.
Guide confirms the deletion.
System deletes the content and displays a success message.
Alternate Flows:

Guide cancels the deletion: Guide can choose not to delete the content.
Exception Flows:

System fails to delete the content due to a technical issue.

***




* Use Case: Search
Actors: Guides, Users

Brief Description: Users search for specific content or topics within the website.

Preconditions: User is on the website with search functionality accessible.

Postconditions: Search results are displayed based on the query.

Basic Flow:

User inputs search criteria into the search bar.
System processes the search query.
System retrieves and displays matching results.
User views the results.
Alternate Flows:

No results found: System displays a "no results" message.
Exception Flows:

Search function is unavailable due to system maintenance.

***




