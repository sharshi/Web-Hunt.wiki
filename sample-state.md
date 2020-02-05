```js
{
  "entities": {
    "products": {
      "3": {
        "id": 3,
        "launchDate": "2012-04-23T18:25:43.511Z",
        "title": "Snaptalk",
        "tagline": "The quickest way to share a second!",
        "description": "A new way to share ...",
        "website": "https://snaptalk.com",
        "thumbnail": "https://www.snapchat.com/static/style-guide/images/ghost/ghost.svg",
        "status": true,
        "youtube": "/OfficialSnaptalk",
        "twitter": "@Snaptalk",
        "authorId": 11,
        "reviewIds": [35,77],
        "upVoteUserIds" [45,46,47]
      },
      "6": {
        "id": 6,
        "launchDate": "2001-04-23T18:25:43.511Z",
        "title": "Friendster",
        "tagline": "social networking site based in Mountain View, CA,",
        "description": "An old way to share ...",
        "website": "http://www.friendster.com",
        "thumbnail": "https://upload.wikimedia.org/wikipedia/en/e/e3/Friendster_screenshot.jpg",
        "status": false,
        "authorId": 4,
        "upVoteUserIds" [48,49,50]
      }
    },
    "users": {
      "13": {
        "id": 13,
        "username": "sam_i_am",
        "email": "hello@gmailmail.com",
        "profilePicture": "https://cdn.imagetimelandtogo.com/photo/samiam-967334_960_720.jpg",
        "huntedProductIds": [4,5,6],
        "reviewIds": [1]
      },
      "14": {
        "id": 14,
        "username": "red_buffalo",
        "email": "red_buffalo@gmailmail.com",
        "profilePicture": "https://cdn.imagetimelandtogo.com/photo/red_buffalo-967334_960_720.jpg",
        "huntedProductIds": [3],
        "reviewIds": [35,77]
      }
    },
    "reviews": {
      "10": {
        "id": 10,
        "reviewerId": 13,
        "productId": 1,
        "title": "Amazing product!",
        "text": "I'm looking forward to using this on a daily basis.",
        "upVoteUserIds" [51,52,53]
      },
      "11": {
        "id": 11,
        "reviewerId": 13,
        "productId": 37,
        "title": "Total timesaver",
        "text": "This app helps me sreamline my daily schedule.",
        "upVoteUserIds" [54,55,56]
      },
      "12": {
        "id": 12,
        "reviewerId": 14,
        "productId": 248,
        "title": "Thanks!",
        "text": "It's always a pleasure hearing positive feedback from users.",
        "parentReview": 11,
        "upVoteUserIds" [57]
      }
    },
    "topics": {
      "1": {
        "id": 1,
        "name": "tech"
      },
      "2": {
        "id": 2,
        "name": "machine-learning"
      },
      "3": {
        "id": 3,
        "name": "AI"
      },
      "4": {
        "id": 4,
        "name": "'crypto'"
      }
    },
    "productsTopics": {
      "4": {
        "id": 4,
        "productId": 3,
        "topicId": 4
      }
    }
  },
  "ui": {
    "loading": false
  },
  "errors": {
    "login": [
      "Incorrect username/password combination"
    ]
  },
  "session": {
    "currentUser": {
      "id": 25,
      "name": "heyo cool"
  }
}
```