# Sample State
```javascript
{
  entities: {
    games: {
      1: {
        id: 1,
        game_name: "Happy fun Times",
        uploader_id: 11,
      },
      2: {
        id: 2,
        body: "Mill sim 3",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    users: {
      42: {
        id: 42,
        username: "Leisurellama",       
      },
      69: {
        id: 69,
        username: "Frank_the_Tank",
      }
    },
    reviews: {
        1: {
           id: 1, 
           reviewerId: 42,
           gameId: 7,
           body: "This game is great, highly reccomended"
        }
    }
  },
  cart: {
	  3: {
		  userId: 23,
		  gameId: 4
	  }
  }
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review can't be blank"],
  },
  session: { currentUserId: 25 }
}
```

