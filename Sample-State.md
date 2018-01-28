# Sample State
```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        img_url: "https://static.pexels.com/photos/104827/cat-pet-animal-domestic-104827.jpeg"
        body: "I am a kitty.",
        author_id: 23,
        likes: 89,
// current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        img_url: "https://static.pexels.com/photos/20787/pexels-photo.jpg"
        body: "kitty party!",
        author_id: 25,
        likes: 60,
        current_user_likes: true
      },
      3: {
        id: 3,
        img_url: "https://static.pexels.com/photos/177809/pexels-photo-177809.jpeg"
        body: "my name is monster",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "teamcorgi",
        img_url: "https://pbs.twimg.com/profile_images/378800000532546226/dbe5f0727b69487016ffd67a6689e75a.jpeg"
      }
      46: {
        id: 46,
        username: "cat_meow",
        img_url: "http://r.ddmcdn.com/s_f/o_1/cx_0/cy_157/cw_1327/ch_1327/w_720/APL/uploads/2013/01/smart-cat-article.jpg"
      },
      93: {
        id: 93,
        username: "brianiswinston",
        img_url: "https://d4n5pyzr6ibrc.cloudfront.net/media/27FB7F0C-9885-42A6-9E0C19C35242B5AC/4785B1C2-8734-405D-96DC23A6A32F256B/thul-90efb785-97af-5e51-94cf-503fc81b6940.jpg?response-content-disposition=inline"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["Photo body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 29,
      username: "kitty_lover",
      img_url: "http://r.ddmcdn.com/s_f/o_1/cx_462/cy_245/cw_1349/ch_1349/w_720/APL/uploads/2015/06/caturday-shutterstock_149320799.jpg"
    }
  }
}
```