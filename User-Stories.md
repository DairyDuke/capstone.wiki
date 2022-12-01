# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, user image, and preferred password on a clearly laid out form.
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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent posts.
      * So that I can easily log out to keep my information secure.

## Books

### Create New Book

* As a logged in user, I want to be able to create a new book for the website.
  * On any page, an option in the NavBar in the user's menu to `Create Book` will exist.
  * Clicking this link will open a modal with a form submission to enable creation.
    + Successfull submission will redirect user to `Book Details` page.

### Viewing Books

* As a logged in _or_ logged out user, I want to be able to view a selection of recommended books.
  * When I am logged in and on the `/` page:
    * Have access to a list of my currently reading and want to read books.
    * I can view an assortment of other books currently being read or want to be read by other users.
  * When I am logged in and on the `/mybooks` page:
    * I can view all of my added books and their details.
    * I am able to change the view to see only their covers for a more aesthetically pleasing view.
    * I am able to only display books based on my 'Read', 'Want to Read', 'Currently Reading', or customized shelves.

* As a logged in _or_ logged out user, I want to be able to view a specific Book and its associated Reviews.
  * When I'm on the `/books/:bookId` page:
    * I can view the content of the Book, as well as the associated Reviews and recommendations.

### Update Book Details

* As a logged in user, I want to be able to supply updated information to a book, should there be an error or missing detail.
  * When I am logged in and on the `/books/:bookId` page:
    * An option will be available to edit details of a book.
    * Upon successful submission, details will be updated.

### Deleting a Book

* As a logged in user, I want to be able to remove a book from the website.
  * When I am logged in and on the `/books/:bookId` page:
    * There will be an option to request book deletion.
    * Upon successful submission, user will be redirected to `/` page after a message of successful deletion is shown.

## Bookshelves

### Add Books to Bookshelf

* As a logged in user, I want to be able to add books to my account.
  * On any page a Book is displayed, an option to add it will exist.
  * Clicking the add button will bring up a modal with a selection for 'Read', 'Want to Read', and 'Currently Reading' bookshelves.
      + These are built-in shelves.
      + I would also like my custom shelves to be an option.

### Remove Books from Bookshelf

* As a logged in user, I want to be able to remove a book from a bookshelf.
  * On any page a Book is displayed, an option remove it will exist.
  * Clicking on this remove button will prompt the user if they wish to move it to a different bookshelf or remove it from the account completely.
    * Upon confirmation of removal, book will be removed from shelf.
    * I also remove it from custom shelves in this way.

### Creating Bookshelves

* As a logged in user, I want to be able to create custom bookshelves to organize my collection:
  * I want to be able to specify the name of my new shelf.
  * I want to be able to add books to multiple shelves.

### Viewing Bookshelves

* As a logged in user, I want to be able to see the list of my customed bookshelves in the 'My Books' page:
  * When I click on a bookshelf I want it to adjust the list of books shown to me.

### Editing Bookshelves

* As a logged in user, I want to be able to quickly edit the name of a bookshelf:
  * I want to be able to change bookshelves whenever the urge strikes me.
    * On the 'My Books' page, a symbol next to every custom bookshelf will allow for quick editing of the name without reloading.

### Deleting Bookshelves

* As a logged in user, I want to be able to remove a bookshelf entirely:
  * I want to quickly delete a bookshelf but not lose all of the books kept inside.
    * On the 'My Books' page, a symbol next to every custom bookshelf will allow for quick deleting.
    * Once clicked a confirmation modal will appear and the bookshelf will be removed from the list.

## Creators

### Create a Creator
* As a logged in user, I want to be able to create a new Creator entry for the website.
  * On any page a Book details are on display, an option to `Add Creator` will exist.
  * Clicking this link will open a modal with a form submission to enable creation.
  * This will allow me to specify the role, name, profile image, and summary of the creator.
    + Successfull submission will redirect user back to Book's details page.

### View a Creator

* As a logged in or logged out user, I want to see creators associated with the Books displayed.
  * On a Book's detailed page, I would like to see the creator's role, name, profile picture, and a short summary.
  * When a list of books are displayed, I want the names of the associated creators to be displayed.

### Edit a Creator

* As a logged in user, I want to be able to quickly edit the details of a Creator:
  * Whenever the full details of a Creator are on display, an option to edit will exit.
  * This option will open an edit modal which will populate with the current information.
  * Unpon successful submission, the modal will close and the details will be refreshed.

### Delete a Creator

* As a logged in user, I want to be able to delete a Creator:
  * Whenever the full details of a Creator are on display, an option to delete will exit.
  * This option will open a modal asking for confirmation. 
  * Unpon successful submission, the modal will close and the details will be removed.
  * For books lacking creators, an option to creator one will be present, mirroring the 'Create a Creator' modal form.

## Reviews

### Creating Reviews

### Viewing Reviews

### Editing Reviews

### Deleting Reviews