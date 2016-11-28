### Queries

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

### Mutations
Createsession (email, password)
 - token (string) (JWT token)
 - error (string) (Only used if something goes wrong with the login)

When somethign went wrong, there is no output, otherwise the updated vote is returned.
Score needs to be between 0 and 100, and the total score of all votes combined (except for the previous vote on the same song_id) can not exceed 100.
UpdateVote (song_id, score)
 - song_id (int)
 - user_id (int)
 - score (int)


Example:
mutation {
  CreateSession(email: "user@example.com", password:"test") {
    token, error
  }
}