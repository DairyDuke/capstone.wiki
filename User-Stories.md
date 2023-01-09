# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, user image, and preferred password on a clearly laid out form.
    * I would like to be able to select my intended role - User or Librarian. (As of this time, only the Librarian role is available).
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent posts.
      * So that I can easily log out to keep my information secure.

## Books

### Create New Book

* As a logged-in user with a Librarian role, I want to be able to create a new book for the website.
  * On any page, an option in the NavBar in the user's menu to `Create Book` will exist.
  * Clicking this link will open a modal with a form submission to enable creation.
    + Successful submission will redirect the user to the `Book Details` page.

### Viewing Books

* As a logged in _or_ logged out user, I want to be able to view a selection of recommended books.
  * When I am logged in and on the `/` page:
    * Have access to a list of my "Currently Reading" and "Want to Read" books.
    * I can view an assortment of other books currently being read or want to be read by other users.
  * When I am logged in and on the `/mybooks` page:
    * I can view all of my added books and their details.
    * I can see all of my Bookshelves and Custom Bookshelves.
    * I can see what is on my "Currently Reading" and "Want to Read" shelves.


* As a logged in _or_ logged out user, I want to be able to view a specific Book and its associated Reviews.
  * When I'm on the `/books/:bookId` page:
    * I can view the content of the Book and any other associated details.

### Update Book Details

* As a logged-in user with a Librarian role, I want to be able to supply updated information to a book, should there be an error or missing detail.
  * When I am logged in and on the `/books/:bookId` page:
    * An option will be available to edit the details of a book.
    * Upon successful submission, details will be updated.

### Deleting a Book

* As a logged-in user with a Librarian role, I want to be able to remove a book from the website.
  * When I am logged in and on the `/books/:bookId` page:
    * There will be an option to request book deletion.
    * Upon successful submission, the user will be redirected to the `/` page after a message of successful deletion is shown.

## Bookshelves

### Add Books to Bookshelf

* As a logged-in user, I want to be able to add books to my account's shelves.
  * On the book details page an option will display if it is on a shelf and to add it will exist.
  * Clicking the button will bring up a modal with a selection for 'Read', 'Want to Read', and 'Currently Reading' bookshelves.
      + These are built-in shelves.
      + I would also like my custom shelves to be an option.

### Remove Books from Bookshelf

* As a logged-in user, I want to be able to remove a book from a bookshelf.
  * On the book's details page, the option that shows the current shelf can be used to remove it.
  * Clicking on this button will bring up the same interface as adding a book to a shelf.
    * Clicking the button with a "✔️" will remove it from that shelf.
    * I also remove it from custom shelves in this way.

### Creating Bookshelves

* As a logged-in user, I want to be able to create custom bookshelves to organize my collection:
  * I want to be able to specify the name of my new shelf.
  * I want to be able to add books to multiple shelves.
  * On the 'MyBooks' page the option to add a shelf will be displayed under the existing shelves.

### Viewing Bookshelves

* As a logged-in user, I want to be able to see the list of my customed bookshelves on the 'My Books' page:

### Editing Bookshelves

* As a logged-in user, I want to be able to edit the name of a bookshelf quickly:
  * I want to be able to change bookshelves whenever the urge strikes me.
    * On the 'My Books' page, a symbol next to every custom bookshelf will allow for quick editing of the name without reloading.

### Deleting Bookshelves

* As a logged-in user, I want to be able to remove a bookshelf entirely:
  * I want to quickly delete a bookshelf, removing this 'Pseudo tag' from any books but not deleting them from the site.
    * On the 'My Books' page, a symbol next to every custom bookshelf will allow for quick deleting.
    * Once clicked a confirmation modal will appear and the bookshelf will be removed from the list.

## Creators (Not Implemented yet)

### Create a Creator
* As a logged-in user, I want to be able to create a new Creator entry for the website.
  * On any page a Book details are on display, an option to `Add Creator` will exist.
  * Clicking this link will open a modal with a form submission to enable creation.
  * This will allow me to specify the role, name, profile image, and summary of the creator.
    + Successful submission will redirect user back to Book's details page.

### View a Creator

* As a logged in or logged out user, I want to see creators associated with the Books displayed.
  * On a Book's detailed page, I would like to see the creator's role, name, profile picture, and a short summary.
  * When a list of books are displayed, I want the names of the associated creators to be displayed.

### Edit a Creator

* As a logged in user, I want to be able to quickly edit the details of a Creator:
  * Whenever the full details of a Creator are on display, an option to edit will exit.
  * This option will open an edit modal which will populate with the current information.
  * Upon successful submission, the modal will close and the details will be refreshed.

### Delete a Creator

* As a logged in user, I want to be able to delete a Creator:
  * Whenever the full details of a Creator are on display, an option to delete will exit.
  * This option will open a modal asking for confirmation. 
  * Upon successful submission, the modal will close and the details will be removed.
  * For books lacking creators, an option to creator one will be present, mirroring the 'Create a Creator' modal form.

## Reviews (Not Implemented Yet)

### Creating Reviews

### Viewing Reviews

### Editing Reviews

### Deleting Reviews