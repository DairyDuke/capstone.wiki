## DATABASE SCHEMA
![image](https://user-images.githubusercontent.com/32800127/204655065-1d90034e-c298-42b4-9409-03bc1aac8ba8.png)

## Summary of Routes
```
/auth - GET - Returns current User data.
/auth/login - POST - Logs in current User.
/auth/logout - POST - Logs out current User.
/auth/signup - POST - Allows current User to create an account.

/books - GET - Gets all Books available on website.
/books/:bookId - GET - Gets specific Book details.
/books - POST- Creates a new book.
/books/:bookId - PUT - Edits a current Book entry.
/books/:bookId  - DELETE - Deletes a current Book entry.

/bookshelves - GET - Get all Bookshelves owned by current User.
/bookshelves/:shelfId - GET - Get specific Bookshelf details and more detailed Books-in-shelf list.
/bookshelves - POST - Create a new Bookshelf.
/bookshelves/:shelfId - PUT - Update a Bookshelf name.
/bookshelves/:sheldId - DELETE - Delete a Bookshelf.

/books/:bookId/bookshelf - POST - Adds a Book to a User's Bookshelf.
/books/:bookId/bookshelf - DELETE - Removes a Book from a User's Bookshelf.

/reviews - GET - Get all Reviews by current User.
/reviews/:bookId - GET - Get all Reviews for specific Book.
/reviews/:bookId - POST - Post a review for a specific Book.
/reviews/:bookId/:reviewId - PUT - Edit a Review for a Book.
/reviews/:bookId/:reviewId - DELETE - Delete a Review for a Book.
```
## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": ["Unauthorized"],
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Current user does not have <action> rights",
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /auth
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "profileImageUrl": "www.image.jpeg"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "Email provided not found.",
          "password": "Password was incorrect.",
          "password": "No such user exists."
      }
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "username": "Demo",
      "email": "demo@aa.io",
      "profileImageUrl": null
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "This field is required.",
          "password": "This field is required."
      }
    }
    ```

### Log Out Current User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: True
* Request
  * Method: POST
  * URL: /auth/logout
  * Headers:
    * Content-Type: application/json
  * Body: None


* Error Response: No User Found
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "user": "No current user session."
      }
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User successfully logged out."
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "max_capacity",
      "email": "max@gmail.com",
      "password": "secret password",
      "profileImageUrl": "https://www.johnny.jpeg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 6,
      "email": "max@gmail.com",
      "username": "max_capacity",
      "profileImageUrl": "https://www.johnny.jpeg",
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "Email address is already in use."
      }
	}
    ```

* Error response: User already exists with the specified username
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "username": "Username address is already in use."
      }
	}
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "errors": {
          "username": "This field is required.",
          "email": "This field is required.",
          "password": "This field is required."
	  }
	}
    ```

## Books

### Get all Books

Returns all the books available on the site.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /books
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "Books": [
        {
            "AverageRating": 4.0,
            "Cover": "https://i.imgur.com/WcyUU0W.jpg",
            "Creators": [
                {
                    "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
                    "creatorImageUrl": "https://i.imgur.com/xHHfcf4.jpg",
                    "id": 1,
                    "name": "tamsyn muir",
                    "role": "author",
                    "summary": "TAMSYN MUIR is the bestselling author of the Locked Tomb Trilogy, which begins with Gideon the Ninth, continues with Harrow the Ninth, and concludes with Alecto the Ninth. Her short fiction has been nominated for the Nebula Award, the Shirley Jackson Award, the World Fantasy Award and the Eugie Foster Memorial Award. A Kiwi, she has spent most of her life in Howick, New Zealand, with time living in Waiuku and central Wellington. She currently lives and works in Oxford, in the United Kingdom.",
                    "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
                }
            ],
            "Shelved": [
                {
                    "bookshelfName": "read",
                    "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
                    "id": 1,
                    "protected": true,
                    "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
                    "userId": 1
                }
            ],
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "genre": "fantasy",
            "id": 1,
            "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman. Gideon has a sword, some dirty magazines, and no more time for undead nonsense.",
            "title": "Gideon the Ninth",
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
        },
    ]
}
    ```

### Get specific Book details

Returns details of specific book determined by book's id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /books/:bookId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "title": "gideon the ninth",
          "genre": "fantasy",
          "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman.",
          "Cover": "link_to_cover",
          "Creators": [
            {
              "id": 1,
              "role": "author",
              "name": "tamsyn muir",
              "creatorImageUrl":"image_of_author",
              "summary":"TAMSYN MUIR is the bestselling author of the Locked Tomb Trilogy, which begins with Gideon the Ninth, continues with Harrow the Ninth, and concludes with Alecto the Ninth. Her short fiction has been nominated for the Nebula Award, the Shirley Jackson Award, the World Fantasy Award and the Eugie Foster Memorial Award. A Kiwi, she has spent most of her life in Howick, New Zealand, with time living in Waiuku and central Wellington. She currently lives and works in Oxford, in the United Kingdom."
            }
          ],
          "Reviews": [
            {
                "bookId": 2,
                "createdAt": "Sun, 27 Nov 2022 18:41:26 GMT",
                "id": 4,
                "rating": 5.0,
                "reviewText": "Another fun adventure with my favorite lazy over powered character. I find myself chuckling every time they meet a new character and just happens to look like a young women. If you've enjoyed the other volumes in this cozy Isekai series, you'll love this one also.",
                "updatedAt": "Sun, 27 Nov 2022 18:41:26 GMT",
                "userId": 2
            },
          ],
          "Shelved": "currently reading"
    }
    ```

* Error response: Couldn't find a Book with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Book couldn't be found",
    }
    ```

### Create a Book

Create a new book, returns confirmation of submission and new book.

* Require Authentication: True
* Require proper authorization: User must belong to the "Librarian" position or above.
* Request
  * Method: POST
  * URL: /books
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
    "cover_image_url": "https://i.imgur.com/nhyr6gN.jpg",
    "createdAt": "Wed, 30 Nov 2022 20:28:02 GMT",
    "genre": "science fiction",
    "id": 4,
    "summary": "The Matrix is a world within the world, a global consensus-hallucination, the representation of every byte of data in cyberspace...Henry Dorsett Case was the sharpest data-thief in the business, until vengeful former employees crippled his nervous system. But now a new and very mysterious employer recruits him for a last-chance run. The target: an unthinkably powerful artificial intelligence orbiting Earth in service of the sinister Tessier-Ashpool business clan. With a dead man riding shotgun and Molly, mirror-eyed street-samurai, to watch his back, Case embarks on an adventure that ups the ante on an entire genre of fiction.",
    "title": "neuromancer",
    "updatedAt": "Wed, 30 Nov 2022 20:28:02 GMT"
     }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "title": "gideon the ninth",
          "genre": "fantasy",
          "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman.",
          "Cover": "link_to_cover",
          "Creators": [
            {
              "id": 1,
              "role": "author",
              "name": "tamsyn muir",
              "creator_image_url":"image_of_author",
              "summary":"TAMSYN MUIR is the bestselling author of the Locked Tomb Trilogy, which begins with Gideon the Ninth, continues with Harrow the Ninth, and concludes with Alecto the Ninth. Her short fiction has been nominated for the Nebula Award, the Shirley Jackson Award, the World Fantasy Award and the Eugie Foster Memorial Award. A Kiwi, she has spent most of her life in Howick, New Zealand, with time living in Waiuku and central Wellington. She currently lives and works in Oxford, in the United Kingdom."
            }
          ],
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
	      "title": "This field is required.",
	      "genre": "This field is required.",
        "cover_image_url": "This must be a URL or blank.",
	      "role": "This field is required.",
	      "name": "This field is required.",
        "creator_image_url": "This must be a URL or blank.",
       }
    }
    ```

### Edit a Book

Updates and returns an existing Book.

* Require Authentication: true
* Require proper authorization: User must belong to the "Librarian" position or above.
* Request
  * Method: PUT
  * URL: /books/:bookId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
        "title": "gideon the ninth",
        "genre": "fantasy",
        "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman.",
        "cover_image_url": "URL - null acceptable",
        "creators": [
            {
              "role": "author",
              "name": "tamsyn muir",
              "creator_image_url": "URL - null acceptable",
              "summary": "Can be Null"
            }
          ],
        }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "title": "gideon the ninth",
          "genre": "fantasy",
          "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman.",
          "Cover": "link_to_cover",
          "Creators": [
            {
              "id": 1,
              "role": "author",
              "name": "tamsyn muir",
              "creator_image_url":"image_of_author",
              "summary":"TAMSYN MUIR is the bestselling author of the Locked Tomb Trilogy, which begins with Gideon the Ninth, continues with Harrow the Ninth, and concludes with Alecto the Ninth. Her short fiction has been nominated for the Nebula Award, the Shirley Jackson Award, the World Fantasy Award and the Eugie Foster Memorial Award. A Kiwi, she has spent most of her life in Howick, New Zealand, with time living in Waiuku and central Wellington. She currently lives and works in Oxford, in the United Kingdom."
            }
          ],
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
	      "title": "This field is required.",
	      "genre": "This field is required.",
        "cover_image_url": "This must be a URL or blank.",
	      "role": "This field is required.",
	      "name": "This field is required.",
        "creator_image_url": "This must be a URL or blank.",
       }
    }
    ```

* Error response: Couldn't find a Book with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Book couldn't be found",
    }
    ```

### Delete a Book

Deletes an existing Book.

* Require Authentication: true
* Require proper authorization: User must belong to the "Librarian" position or above.
* Request
  * Method: DELETE
  * URL: /books/:bookId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Book with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Book couldn't be found",
    }
    ```

## Bookshelves

### Get all Shelves

Returns all the bookshelves owned the selected user.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /bookshelves
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
      "Bookshelves": [
        {
          "bookshelf_name": "read",
          "total_books_in_shelf": 10,
          "Books":[
            {
              "id": 2,
              "title": "gideon the ninth"
            }
          ]
        },
        {
          "bookshelf_name": "want to read",
          "total_books_in_shelf": 0,
          "Books":[
            {
              "id": 3,
              "title": "storm front"
            }
          ]
        },
        {
          "bookshelf_name": "currently reading",
          "total_books_in_shelf": 0,
          "Books":[]
        }
        ]
      }
    ```

### Get a specific Shelf

Returns specific bookshelves owned the selected user and books contained.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /bookshelves/:shelfId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
          "bookshelf_name": "read",
          "total_books_in_shelf": 10,
          "Books":[
            {
              "id": 2,
              "title": "",
              "genre": "fantasy",
              "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman.",
              "Cover": "link_to_cover",
              "Creators": [
                {
                  "id": 1,
                  "role": "author",
                  "name": "tamsyn muir",
                  "creatorImageUrl":"image_of_author",
                  "summary":"TAMSYN MUIR is the bestselling author of the Locked Tomb Trilogy, which begins with Gideon the Ninth, continues with Harrow the Ninth, and concludes with Alecto the Ninth. Her short fiction has been nominated for the Nebula Award, the Shirley Jackson Award, the World Fantasy Award and the Eugie Foster Memorial Award. A Kiwi, she has spent most of her life in Howick, New Zealand, with time living in Waiuku and central Wellington. She currently lives and works in Oxford, in the United Kingdom."
                }
             ],
             "AverageRating": 4.23
            }
          ]
        }
    ```

* Error response: Couldn't find a Shelf with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No such shelf exists.",
    }
    ```

### Create a Shelf

Create a new shelf.

* Require Authentication: True
* Request
  * Method: POST
  * URL: /bookshelves
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
        "bookshelf_name": "summer reading",
        }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "bookshelf_name": "summer reading",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
	      "bookshelf_name": "This field is required."
       }
    }
    ```


### Edit a Shelf

Updates and returns an existing Shelf.

* Require Authentication: true
* Require proper authorization: Bookshelf must belong to user.
* Request
  * Method: PUT
  * URL: /bookshelves/:shelfId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
        "bookshelf_name": "friend reccomends",
        }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "bookshelf_name": "friend reccomends",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
	      "bookshelf_name": "This field is required."
       }
    }
    ```

* Error response: Couldn't find a Bookshelf with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bookshelf couldn't be found",
    }
    ```

### Delete a Shelf

Deletes an existing Bookshelf.

* Require Authentication: true
* Require proper authorization: Bookshelf must belong to user.
* Request
  * Method: DELETE
  * URL: /bookshelves/:shelfId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Bookshelf with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bookshelf couldn't be found",
    }
    ```

### Add a Book to a Bookshelf

Allows the current user to add a book to a bookshelf. They must add it to one of their three staple shelves. They can also add it to any number of additional shelves except for the initial three.

* Require Authentication: True
* Require proper authorization: Bookshelf must belong to user.
* Request
  * Method: POST
  * URL: /books/:bookId/bookshelf
  * Body:

    ```json
       {
        "bookshelf_name": "read",
        "custom_bookshelf_name": "can be null"
       }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
        "message": "<book_title> successfully added to <bookshelf_name>!",
       }
    ```

### Remove book from bookshelf

Allows the current user to remove a book from a bookshelf. Books removed from staple bookshelves will be removed from all bookshelves.

* Require Authentication: True
* Require proper authorization: Bookshelf must belong to user.
* Request
  * Method: Delete
  * URL: /books/:bookId/bookshelf
  * Body:

    ```json
       {
        "bookshelf_name": "read"
       }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
        "message": "<book_title> successfully removed from <bookshelf_name>!",
       }
    ```

## Reviews

### Get all Reviews by current User
  /reviews
### Get all Reviews for specific Book
  /reviews/:bookId
### Post a Review
  /reviews/:bookId
### Edit a Review
  /reviews/:bookId
### Delete a Review
  /reviews/:bookId

