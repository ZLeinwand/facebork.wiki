```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: 'Miss Emma VanDeusen',
        avi_url: 'http://kjnslafnjsdfgkndfs.jpg',
        posts: [7, 14, 18, 69, 420],
        friends: [2, 6, 9, 22, 48]
        },
      2: {
        id: 2,
        name: 'Baxter Martinez',
        avi_url: 'http://kjnsfdkfsjksf.jpg',
        posts: [4, 8, 12, 16, 22],
        friends: [1, 5, 6, 9, 15]
        }
      }
    posts: {
      34: {
        id: 34,
        authorId: 2,
        wallId: 2,
        body: 'I LOVE BALL',
        comments: [999]
      48: {
        id: 48,
        authorId: 1,
        wallId: 2,
        body: 'LETS PLAY',
        comments: [34, 777, 860]
        }
      }
    comments: {
      860: {
        id: 860,
        postId: 48,
        authorId: 2,
        comment: 'OMG YESSSSSS'
        {
      999: {
        id: 999,
        postId: 34,
        authorId: 80,
        comment: 'ME TOO WOW'
        }
      }
    }
  ui: {
    loading: true //or false
  }
  errors: {
    login: ['invalid credentials'],
    postForm: ['body cannot be blank'],
    commentForm: ['comment cannot be blank'],
    signUpForm: ['username already exists', 'invalid email']
  }
  session: {
    id: 1
  }
}
