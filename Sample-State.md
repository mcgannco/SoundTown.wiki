{
  entities: {
    songs: {
      1: {
        id: 1,
        title: “random_song_title”,
        artist_name: “random_artist name”,
        aduio_url: “http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.mp3”,
        created_at: 1/1/2010
      },
      2: {
        id: 2,
        title: “random_song_title”,
        artist_name: “random_artist name”,
        aduio_url: “http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.mp3”,
        created_at: 1/1/2012
      }
    },
	comments: {
      11: {
        id: 11,
        user_id: 2,
        body: “this song is the best”
        song_id: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.mp3”
      }
      13: {
        id: 44,
        user_id: 5,
        body: “this song is the worst”
        song_id: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.mp3”
      }
    }
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    // NOTE: This user is not stored in the users slice as well
    // If we do want to store it there, we only need an ID here
    // For example: `currentUserId: 57`
    currentUser: {
      id: 57,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}