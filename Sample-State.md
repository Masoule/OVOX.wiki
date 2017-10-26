``` javascript   
{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "journey",
        artist_name: "Le Trio Joubran",
        description: "from the new album journey",
        genre: "world",
        owner_id: 11,
        track: "",
        image: "",
        comments: [comment_id1,comment_id2,..] //an array of comment IDs
        likes: 12,  //potential feature
        current_user_likes: false //potential feature
      },
      ...
    },  
    users: {
      1: {
        id: 11,
        username: "masoule",
        image: "",
        full_name: "salome siavoshi",
        country: "USA",
        website: "",
        Tracks: [track_id1, track_id2,..],
        follows: [user_id1, user_id2,..], //potential feature
        followers: [user_id1,user_id2,..], //potential feature
        liked_tracks: [track_id1,..] // ?
      },
      ...
    },
    ,
    comments: {
      1: {
        id: 11,
        body: "beautiful!",
        track_id: 1,
        user_id: 2,
      },
      ...
    },
  },
  current_stream: {   // the track in the audioplayer
    1: {
      track_id: 1,
      playing: true,  //true for playing, false for paused
      play_status: 64, //how far the track is played, in seconds  
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    TrackForm: [""],
    CommentForm: ["please enter a text"],
  },
  session: {
    id: 1,
    username: "masoule",
    img_url: ""
  }
}
```