# SoundTown Routes

### Frontend Routes
* /login
* /signup
* /sounds - homepage
* /users/:userId - user profile
* /search - song search
* /song/:songId - song profile
* /song/:songId/comment - comment on a song

### API Endpoints
**users**
* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up

**songs**
* GET /api/songs - returns relevant songs (filtered by data/params)
* GET /api/songs/:id - returns song

**comments**
* POST /api/comments - comment on a song
* DELETE /api/comments/:id - delete comment for a song
