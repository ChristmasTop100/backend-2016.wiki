## Queries

Users
 - id (string)
 - name (string)
 - votes (List of Votes type)

Songs
 - title (string)
 - artist (string)
 - url (string) (spotify web url)
 - image (string) (url to spotify image)
 - votes (List of Votes type)

Votes
 - song_id (int)
 - user_id (int)
 - score (int)
 - users (single user type)
 - songs (single song type)

## Mutations
###Createsession (email, password)
 - token (string) (JWT token)]
 - user (user object, same as users queries)

Either be logged in or provide an email and login token to update the password.
###UpdateUser (password, email, token)
 - name
 - id

When something went wrong, an error will be returned, otherwise the updated vote is returned.
Score needs to be between 0 and 100, and the total score of all votes combined (except for the previous vote on the same song_id) can not exceed 100.
### UpdateVote (song_id, score)
 - song_id (int)
 - user_id (int)
 - score (int)


Example:
mutation {
  CreateSession(email: "user@example.com", password:"test") {
    token,
    user {
      id, 
      name
    }
  }
}