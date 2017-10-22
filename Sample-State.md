    {
      entities: {
        tracks: {
          1: {
            id: 1,
            title: "blue",
            description: "a new song",
            genre: "electronic",
            user_id: 11,
            comments: [comment_id1,comment_id2,..] //an array of comment IDs
            likes: 12,  //potential feature
            current_user_likes: false //potential feature
          },
          ...
        },
        current_stream: {   // the track in the audioplayer
          1: {
            track_id: 1,
            playing: true,  //true for playing, false for paused
            play_status: 64, //how far the track is played, in seconds  
          },
        },  
        users: {
          1: {
            id: 11,
            username: "masoule",
            avatar_url: "",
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
