**The rationales for each user story specified in the project requirements:**

# Books
1. <s>As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN), so that I can differentiate books amongst each other. </s>

2. <s>As an owner, I want the book description by scanning it off the book (at least the ISBN), so that I don’t have to waste time typing the details in. </s>

3.<s> As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed, so that I can tell whether I can borrow a book as a borrower, or to get the current status of each of my owned books.</s>

4. <s>As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers, so that I am able to track each book's status.</s>

5.<s> As an owner, I want to view a list of all my books, filtered by status, so that I am able to quickly go through which book type (status) I currently am interested in checking.</s>

6. <s>As an owner, I want to view and edit a book description in my books, so that I can make changes to book descriptions with incorrect inputs. </s>

7. <s> As an owner, I want to delete a book in my books, so that if I no longer have a particular book in my possession, I can remove it. </s>

# User profile
8.<s> As an owner or borrower, I want a profile with a unique username and my contact information, so that any information I store belongs to my user profile and can be kept and referenced later.<s>

9. <s>As an owner or borrower, I want to edit the contact information in my profile, so that if I entered wrong information or need to update my information I am able to do so. </s>

10. <s>As an owner or borrower, I want to retrieve and show the profile of a presented username, so that I can see what the user's profile contains and so that I may be able to contact them through their contact information in the profile description.<s>

# Searching
11. <s>As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords, so that I can more specifically lookup books that I’m looking for more efficiently, and not redundantly look at books that aren’t even available.<s>

12. <s>As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status, so that I know what book it is, who it belongs to, and create a request on said book.<s>

# Requesting 
13.<s> As a borrower, I want to request a book that is not currently accepted or borrowed, so that I can read it.<s>

14. <s> As a borrower, I want to view a list of books I have requested, each book with its description, and owner username, so that I can track which book belongs to who and what the book is about. </s>
15. <s>As an owner, I want to be notified of a request, so that I can accept/decline the requests. </s>
16. <s> As an owner, I want to view all the requests on one of my books, so that I can check all the requests on the selected book and be able to see how many requests there are. </s>
 
# Accepting
17. <s> As an owner, I want to accept a request on one of my books. (Any other requests are declined.) This will help me lend out my book and decline other requests that are piling up on the book. </s>
18. <s> As an owner, I want to decline a request on one of my books, so that the person is notified that I, as the owner, am unwilling to lend out my book to the requester, or have accepted a request already. </s>
19. <s>As a borrower, I want to be notified of an accepted request, so that I know that the owner accepted my request, or if I should look for another owner who owns the same book. </s>
20. <s> As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username, so that I can keep track of all the books I have borrowed and see who the book is from and what it's about. </s>

# Borrowing
21. <s>As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed, so that I can forgo the hassle of entering it by hand and let the app know that the status of the book is "borrowed". </s>
22. <s>As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it, so that I can forgo the hassle of entering it by hand and let the app know that I have acknowledged the status of the book has changed to "borrowed." </s>
23. <s> As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username, so that I can track which books I am currently borrowing and which books I should consider returning. </s>

# Returning
24. <s> As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available, so that I can forgo the hassle of entering it by hand. </s> 
25. <s> As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available, so that I can forgo the hassle of entering it by hand. </s>

# Photograph
26. <s> As an owner, I want to optionally attach a photograph to a book of mine, so that I can quickly identify the book from the picture and show its condition to the borrowers. </s>
27. As an owner, I want to delete any attached photograph for a book of mine, so that I can update the condition of the book.
28. <s> As an owner or borrower, I want to view any attached photograph for a book, so that I can get an idea of the condition of the book. </s>

# Location
29. <s>As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book, so that borrowers know where to pick up the book. </s>
30. <s>As a borrower, I want to view the geo location of where to receive a book I will be borrowing, so that I can know where to pick it up. </s>

# Wow Feature 1: Instant Messaging

### User Stories:
1. <s>As a borrower, I want to be able to chat with the book owner so that I can ask if the book I'm borrowing meets my needs. </s>
2. <s> As an owner, I want to contact a person who previously borrowed one of my books so that I can give them back a bookmark that they forgot. </s>
3. <s> As an owner, I want to contact the borrower of my book so that I know the specific return location is. </s>
4. <s> As an owner, I want to contact the old borrower of my book so that I can charge them for causing damage on my book. </s>
5. <s> As a borrower, I want to be able to chat with the owner of the book so that I can cancel a request that I've placed. </s>
6. <s> As a borrower, I want to be able to chat with the owner of the book so that I can ask about relevant information (condition of book, location compromises etc.) </s>

### Use Case(s) for Instant Messaging
* Name: SendMessage
* Participating actor: Book owner, book borrower.
* Goal: Send a message to borrower or owner.
* Trigger: Pressing chat button.
* Precondition: User has a message to send to owner/borrower.
* Postcondition: User sends message to the borrower/owner of the given book, and the other user receives the message.

Basic Flow: 

1. App displays the chat history (if any) between other user, and provides a text field for user to write message.
2. User enters a message, or any attachments they want to send.
3. User presses the send button. 
4. The message is sent and displayed in the current view.

# Wow Feature 2: Reviews/Reputation of Users

### User Stories:
1. As an owner, I want to create reviews for users that have borrowed my book so that I can let other users know if the particular user is trustworthy or not.

### Use Case(s) for Reviews/Reputation of Users:
* Name: WriteReviewForUser
* Participating actor: Book owner, book borrower.
* Goal: Write a review.
* Trigger: The owner has finished scanning his book.
* Precondition: 
  * The owner wants to write a review.
  * The owner received his book.
* Postcondition: The borrower's profile contains the newly added review.

Basic flow:

1. User is prompted by the app whether he wants to create a review towards the borrower.
2. User enters a rating from 0 to 5 stars.
3. User may elaborate by entering a text review in the field provided. 
4. User presses post review button.
5. User's review is added to the borrower's profile.

