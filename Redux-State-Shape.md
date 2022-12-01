Work in progress...
```LUA
store = {
    session: {
      user:
        email,
        id,
        profileImageUrl,
        username
    },
    Books: {
      <bookId>: {
        AverageRating,
        Cover,
        Creators: [
          {
            id,
            name,
            role,
            summary,
            creatorImageUrl,
            createdAt,
            updatedAt
          }
        ],
        Shelved: [
            {
              id,
            bookshelfName,
            protected,
            userId,
            createdAt,
            updatedAt
            }
        ],
        id,
        title,
        genre,
        summary,
        createdAt,
        updatedAt
      }
      singleBook: {
        Cover,
        Creators: [
            {
              id,
              name,
              role,
              summary,
              creatorImageUrl,
              createdAt,
              updatedAt
            }
          ],
        Reviewed: [
            {
              id,
              bookId,
              userId,
              rating,
              reviewText,
              createdAt,
              updatedAt
            }
        ],
        Shelved: [
            {
              id,
              bookshelfName,
              protected,
              userId,
              createdAt,
              updatedAt
            }
          ],
        id,
        title,
        genre,
        summary,
        createdAt,
        updatedAt
      }
    },
    Bookshelves: {
      <bookshelfName>:
        {
          id,
          userId,
          bookshelfName,
          protected,
          createdAt,
          updatedAt,
          Stacks: [
              {
                id,
                title,
                genre,
                summary,
                createdAt,
                updatedAt
              }
          ]
        }
      },
    Reviews: {},
}
```
