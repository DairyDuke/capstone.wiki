# Feature List

## Books (full CRUD)

- Books are `displayed` in a User's `My Books` page.
- Books are `displayed` in on the `/` page.
- Each book has an individual detailed page.
- Ability to `create` a new book.
- Ability to `update` a book's details.
- Ability to `delete` a book.

## Bookshelves (Full CRUD)

- Each user will have three default bookshelves which can not be edited:
  + `Read`, `Want to Read`, `Currently Reading`.
  + Functions as `Read Status`.
  + Main vehicle for adding to user account.
- Ability to `create` any number of custom bookshelves.
- Ability to `edit` bookshelf names.
- Ability to `delete` custom bookshelves.
- Bookshelves are `displayed` on the `/` and `My Books` page.
  + Bookshelves function as personal filter/tags.

## Shared Feature - Books and Bookshelves

- Users can `add` books to their account by adding to a bookshelf.
- Users can `remove` books from their account by removing from a bookshelf.

## Creators (Full CRUD)

- Creators are `displayed` with their respective books.
- Ability to `create` a Creator entry.
- Ability to `edit` a Creator entry.
- Ability to `delete` a Creator Entry.
- Ability to associate a Creator with a Book.

## New account creation, log in, log out, and guest/demo login

- Users can sign up, log in, and log out.
- Users can use a demo account log in to try the site.
- Users can't use certain features without logging in.
  + All User account links will redirect to login modal.
    - 'My Books', 'Read Status', 'Review', etc..
- Logged out users are directed to the homepage requesting they login or signup.
- Logged in users see a modified version of the homepage.


## Future Goals - Still in production:
## Reviews (Partial CRUD)

- Users can leave reviews for books.
- Users can edit their review.
- Users can delete their review.
- Reviews are displayed on an individual book's detailed page.
- Users' reviews are displayed on their "My Books" page.
- Review averages are displayed whenever a book is listed.

## User Profile Page

- User Profile Page will be a page dedicated to their reading journey.
- Users will be able to edit various sections:
  + Favorites, quotes, reccomendations, stats, etc..

## Account Levels (Bonus)

- Users will have different account levels which will give new functionality:
  + Librarian, Author, Reader.
    - Librarians will be able to add books instantly.
    - Authors will be able to add their own published works and respond to reviews.
    - Readers will be the default user level.

## Search (Bonus)
- Search for books and users.
