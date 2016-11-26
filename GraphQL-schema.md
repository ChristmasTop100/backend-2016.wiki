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

Example:
mutation {
  CreateSession(email: "yaron.tal@oneshoe.nl", password:"test") {
    token, error
  }
}