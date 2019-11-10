# Astrogram Sample State

```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        image_src: "11102019_1.jpg",
        author_id: 1,
        caption: "sample caption Loream Ipsum",
        comments: 9,
        likes: 100,
        commentators_ids: [1, 10, 12,...]
      },
      2: {
        id: 2,
        image_src: "11102019_2.jpg",
        author_id: 2,
        caption: "sample caption 2 Loream Ipsum",
        comments: 13,
        likes: 100,
        commentators_ids: [2, 3, ...]
      },
      3: {
        id: 3,
        image_src: "11102019_3.jpg",
        author_id: 3,
        caption: "sample caption 3 Loream Ipsum",
        comments: 3,
        likes: 100,
        commentators_ids: [2, 3, 5]
      }
    },
    users: {
      1: {
        id: 1,
        username: "sampleUser1",
        posts_id:[1, 3, 10]
      },
      2: {
        id: 2,
        username: "sampleUser2",
        posts_id: [ 2, 4, 5]
      },
      3: {
        id: 3,
        username: "sampleUser3",
        posts_id: [ 6, 7, 8]
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 2,
        post_id: 1,
        body: "sample comment for image 1"
      },
      2: {
        id: 2,
        author_id: 1,
        post_id: 2,
        body: "sample comment for image 2"
      }
    }
  }, 
  ui: {
    loading: true / false
  },
  errors: {
    login: [
      "Incorrect username/password"
    ],
    imageUploadForm: [
      "Must Select an image"
    ]
  },
  session: { 
    currentUserId: 23
  }
}
```
