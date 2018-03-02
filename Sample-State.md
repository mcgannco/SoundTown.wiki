[Sample State](https://drive.google.com/open?id=1H5CQlxgaqtRWlgLO91tY4M2aa_LBZiab)

```javascript
entities: {
 songs: {
  1: {
   id: 1,
   title: "Song Title"
   artist: "Artist Name"
   audioUrl: "http:audioweb/random_song.mp3"
   createdAt: 1/5/2004
    }
 },
 comments: {
  11: {
   id: 11,
   userId: 2,
   body: "this song is the best!"
   songId: 2
  }
 },
 users: {
  34: {
   id: 34,
   userName: "coolUser101",
   imgUrl: "http://maxpixel.com/user/jpg"
  },
  87: {
   id: 87,
   userName: "starWarsUser54",
   imgUrl: "http://maxpixel.com/user/jpg"
  },
  4: {
   id: 4,
   userName: "bestUser909",
   imgUrl: "http://maxpixel.com/user/jpg"
  }
 }
},
ui: {
 loading: true/false
},
errors: {
 login: ["Incorrect username/password combination"],
},
session: {
 currentUser: {
  id: 57,
  userName: "coolUser"
  imgUrl: "http://maxpixel.com/user/jpg"
 }
}

```