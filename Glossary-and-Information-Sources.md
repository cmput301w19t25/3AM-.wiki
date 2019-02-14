# Glossary
**This is a list of special terminology commonly used in the project:**

**Owner/Lender:** The user that owns book(s). They have the ability to lend such books to other users, receive a returned book, read the details of their own books, add books to their collection, edit/view them, and delete them.

**Borrower:** The user that holds a particular book currently. The user can return the book, search the entire collection of available books with keywords, request a book, and notified of an accepted request.

**Borrowed:** A book has been borrowed by another user and is currently unavailable.

**Profile:**  Information about an individual user. Along with name, also includes address, phone number and other  personal information to allow contact when exchanging books 

**Requested:** A status to notify the owner that one or more users are interested in borrowing their book.

**Accepted:** An owner has accepted a request to lend the book to a user. The book becomes unavailable and the owner can specify a location for pickup.

**Available:** A book is made available when no user is currently borrowing the book.

**Geolocation:** A geographical location that the application uses to specify pickup locations of books.

**Firebase:** Google's mobile platform that manages all data real-time in the database. The following application will use Firebase as its backend platform to update the states of the data at any given time.

**User:** A person who uses the 3AM- application. The person can be an owner, and/or a borrower.

**Username:** a word, phrase, number or combination of characters that uniquely identifies a user (borrower or lender). It  is a distinctive alphabetical and numerical set of characters used to identify and gain access to the system.

**Book:** The book that is owned by a certain owner, containing a title, author name, ISBN, photo (optional) and a summary of the book (WOW factor extracted from online). The book also contains a status indicating whether it's available, requested, accepted, or borrowed.

**Book Description** a form of literary criticism in which a book is simply described  or analyzed based on content, style, and merit. A book description may be directly form the author, a reader’s opinion piece, summary of the plot or scholarly review.


**ISBN:** A unique identification number of a given book.


# Information Sources
**This is a list of useful information and links to related products (including slides from labs):**

[Firebase Reference](https://firebase.google.com/docs/reference/) 

[Java Documentation](https://docs.oracle.com/javase/8/docs/)

[Android API Reference](https://developer.android.com/reference/)

[EPL Mobile](https://play.google.com/store/apps/details?id=com.bibliocommons.epl&hl=en)

App that lets users borrow books from the Edmonton Public Library. Our app is similar, although a more
informal version of EPL, with a bigger focus on lending between features. We can also interpret different libraries holding specific books as owners instead.

[Handy Library App](https://play.google.com/store/apps/details?id=com.handylibrary.main&hl=en_US)

The following app has similar features in that it manages a personal book collection or home library, handles scanning of ISBN codes to get book details, allows searching for books online, keeps track of books that an owner may lend to or borrow from friends, and filter books from their collection. This will be a very helpful resource for us.

[Kijiji](https://play.google.com/store/apps/details?id=com.ebay.kijiji.ca)

Kijiji's purpose of buying and selling items is very similar to what our app does but only with books. Kijiji also has some features such as searching and filtering that will be implemented in our app. We can use the app's style to guide design decisions as well.


