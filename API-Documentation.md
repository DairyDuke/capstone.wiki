
## DATABASE SCHEMA
![image](https://user-images.githubusercontent.com/32800127/204655065-1d90034e-c298-42b4-9409-03bc1aac8ba8.png)

<!-- 1: Books -->
<!-- 2: Custom Bookshelves -->
<!-- 3: Reviews -->
<!-- 4: User Profile Page -->

## Summary of Routes
```
/auth - GET - Returns current User data.
/auth/login - POST - Logs in current User.
/auth/logout - POST - Logs out current User.
/auth/signup - POST - Allows current User to create an account.
/auth/current/bookshelves - GET - Get all Bookshelves owned by current User.

/books - GET - Gets all Books available on website.
/books/:bookId - GET - Gets specific Book details.
/books - POST- Creates a new book.
/books/:bookId - PUT - Edits a current Book entry.
/books/:bookId  - DELETE - Deletes a current Book entry.

Still need to write API for Creators
/creators - GET - Gets all Creators currently in Database.
/creators - POST - Creates a new Creator.
/creators/:creatorId - PUT - Edits a Creator.
/creators/:creatorId - DELETE - Deletes a Creator.
/creators/:creatorId/books - POST - Establishes the association between Creator and Book.
/creators/:creatorId/books - DELETE - Removes sthe association between Creator and Book.

/bookshelves - GET - Get all Bookshelves and contents on the website.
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
          "password": "Password was incorrect.",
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
    "Reviewed": [
        {
            "bookId": 1,
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "id": 1,
            "rating": 5.0,
            "reviewText": "I am late in reviewing this, as I finished it over a year ago, but it's a sign of the book's strength that I am still thinking about it! Muir has created a galactic empire upheld by necromancy: Nine houses, each of which governs it own world and specializes in its own form of death magic, all bound together by the Emperor, the immortal Necrolord Prime and his band of super-powerful, undying 'necrosaints' -- the Lyctors.",
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "userId": 1
        },
        {
            "bookId": 1,
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "id": 3,
            "rating": 3.0,
            "reviewText": "I cannot actually believe my hands declared their independence from the auto-control of my brain and gave 3.5 stars and rounded it down to three stars! I can shout at my hands and tell them they are ungrateful! They should have clapped this author’s creativity for this controversial, unique, fantastic plot and good characterization but well, my hands made the right decision! You know why! Okay keep reading and stop yawning in front of me!",
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "userId": 2
        }
    ],
    "Shelved": [
        false,
        false,
        false
    ],
    "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
    "genre": "fantasy",
    "id": 1,
    "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman. Gideon has a sword, some dirty magazines, and no more time for undead nonsense.",
    "title": "Gideon the Ninth",
    "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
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
    "title": "neuromancer",
    "genre": "science fiction",
    "summary": "The Matrix is a world within the world, a global consensus-hallucination, the representation of every byte of data in cyberspace...Henry Dorsett Case was the sharpest data-thief in the business, until vengeful former employees crippled his nervous system. But now a new and very mysterious employer recruits him for a last-chance run. The target: an unthinkably powerful artificial intelligence orbiting Earth in service of the sinister Tessier-Ashpool business clan. With a dead man riding shotgun and Molly, mirror-eyed street-samurai, to watch his back, Case embarks on an adventure that ups the ante on an entire genre of fiction.",
    "cover_image_url": "https://i.imgur.com/nhyr6gN.jpg"
      }
    ```

* Successful Response
  * Status Code: 201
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
        "cover_image_url": "This must be a URL or blank."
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
    "title": "neuromancer",
    "genre": "science fiction",
    "summary": "The Matrix is a world within the world, a global consensus-hallucination, the representation of every byte of data in cyberspace...Henry Dorsett Case was the sharpest data-thief in the business, until vengeful former employees crippled his nervous system. But now a new and very mysterious employer recruits him for a last-chance run. The target: an unthinkably powerful artificial intelligence orbiting Earth in service of the sinister Tessier-Ashpool business clan. With a dead man riding shotgun and Molly, mirror-eyed street-samurai, to watch his back, Case embarks on an adventure that ups the ante on an entire genre of fiction.",
    "cover_image_url": "https://i.imgur.com/nhyr6gN.jpg"
      }
    ```

* Successful Response
  * Status Code: 201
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
    "updatedAt": "Wed, 30 Nov 2022 23:58:54 GMT"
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
        "cover_image_url": "This must be a URL or blank."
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
            "Stacks": [],
            "bookshelfName": "winte2wr reading",
            "createdAt": "Wed, 30 Nov 2022 17:48:46 GMT",
            "id": 11,
            "protected": false,
            "updatedAt": "Wed, 30 Nov 2022 17:48:46 GMT",
            "userId": 1
          },
          {
            "Stacks": [
              {
                "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
                "genre": "modern fantasy",
                "id": 3,
                "summary": "Lost Items Found. Paranormal Investigations. Consulting. Advice. Reasonable Rates. No Love Potions, Endless Purses, or Other Entertainment. Harry Dresden is the best at what he does. Well, technically, he's the only at what he does. So when the Chicago P.D. has a case that transcends mortal creativity or capability, they come to him for answers. For the ''everyday'' world is actually full of strange and magical things\u2014and most don't play well with humans. That's where Harry comes in. Takes a wizard to catch a\u2014well, whatever. There's just one problem. Business, to put it mildly, stinks. So when the police bring him in to consult on a grisly double murder committed with black magic, Harry's seeing dollar signs. But where there's black magic, there's a black mage behind it. And now that mage knows Harry's name. And that's when things start to get interesting. Magic - it can get a guy killed.",
                "title": "Storm Front",
                "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
              }
            ],
            "bookshelfName": "currently reading",
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "id": 3,
            "protected": true,
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "userId": 1
          },
          {
            "Stacks": [],
            "bookshelfName": "want to read",
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "id": 2,
            "protected": true,
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "userId": 1
          },
          {
            "Stacks": [
              {
                "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
                "genre": "fantasy",
                "id": 1,
                "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman. Gideon has a sword, some dirty magazines, and no more time for undead nonsense.",
                "title": "Gideon the Ninth",
                "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
              }
            ],
            "bookshelfName": "read",
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "id": 1,
            "protected": true,
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "userId": 1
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
    "Stacks": [
        {
            "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
            "genre": "fantasy",
            "id": 1,
            "summary": "The Emperor needs necromancers. The Ninth Necromancer needs a swordswoman. Gideon has a sword, some dirty magazines, and no more time for undead nonsense.",
            "title": "Gideon the Ninth",
            "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT"
        }
    ],
    "Users": {
        "email": "demo@aa.io",
        "id": 1,
        "profileImageUrl": "https://i.imgur.com/ljmUlzb.jpg",
        "username": "Demo"
    },
    "bookshelfName": "read",
    "createdAt": "Tue, 29 Nov 2022 14:59:46 GMT",
    "id": 1,
    "protected": true,
    "updatedAt": "Tue, 29 Nov 2022 14:59:46 GMT",
    "userId": 1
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
    "bookshelfName": "summer reading",
    "createdAt": "Thu, 01 Dec 2022 00:08:29 GMT",
    "id": 12,
    "protected": false,
    "updatedAt": "Thu, 01 Dec 2022 00:08:29 GMT",
    "userId": 1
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
    "createdAt": "Thu, 01 Dec 2022 00:08:29 GMT",
    "id": 12,
    "protected": false,
    "updatedAt": "Thu, 01 Dec 2022 00:08:29 GMT",
    "userId": 1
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

  * Error response: User attempted to edit staple shelf: Read, Want to Read, Currently Reading.
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
    "message": "Read, Want to read, Currently Reading shelves can not be edited!"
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
    "bookshelf_id": 12,
    "bookshelf_name": "friend reccomends",
    "message": "Successfully deleted"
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
  * Body: (One or the other must be populated, not both)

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
  * Body: (One or the other must be populated, not both)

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
        "message": "<book_title> successfully removed from <bookshelf_name>!",
       }
    ```

## Creators
### Get all Creators
  /creators -
### Create a Creator
  /creators -
### Edit a Creator
  /creators/:creatorId -
### Delete a Creator
  /creators/:creatorId -

### Add Creator / Book Association
  /creators/:creatorId/books -
### Remove Creator / Book Association
  /creators/:creatorId/books -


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