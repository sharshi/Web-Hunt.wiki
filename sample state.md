```js
{
  "entities": {
    "products": {
      "3": {
        "id": 3,
        "launch_date": "2012-04-23T18:25:43.511Z",
        "title": "Snaptalk",
        "tagline": "The quickest way to share a second!",
        "desctription": "A new way to share ...",
        "website": "https://snaptalk.com",
        "thumbnail": "https://www.snapchat.com/static/style-guide/images/ghost/ghost.svg",
        "status": true,
        "youtube": "/OfficialSnaptalk",
        "twitter": "@Snaptalk",
        "hunter_id": 3,
        "authorId": 11
      },
      "6": {
        "id": 6,
        "launch_date": "2001-04-23T18:25:43.511Z",
        "title": "Friendster",
        "tagline": "social networking site based in Mountain View, CA,",
        "desctription": "An old way to share ...",
        "website": "http://www.friendster.com",
        "thumbnail": "https://upload.wikimedia.org/wikipedia/en/e/e3/Friendster_screenshot.jpg",
        "status": false,
        "hunter_id": 4
      }
    },
    "users": {
      "13": {
        "id": 13,
        "username": "sam_i_am",
        "email": "hello@gmailmail.com",
        "profile_picture": "https://cdn.imagetimelandtogo.com/photo/samiam-967334_960_720.jpg"
      },
      "14": {
        "id": 14,
        "username": "red_buffalo",
        "email": "red_buffalo@gmailmail.com",
        "profile_picture": "https://cdn.imagetimelandtogo.com/photo/red_buffalo-967334_960_720.jpg"
      }
    },
    "reviews": {
      "10": {
        "id": 10,
        "reviewer_id": 13,
        "product_id": 1,
        "title": "Amazing product!",
        "text": "I'm looking forward to using this on a daily basis."
      },
      "11": {
        "id": 11,
        "reviewer_id": 13,
        "product_id": 37,
        "title": "Total timesaver",
        "text": "This app helps me sreamline my daily schedule."
      },
      "12": {
        "id": 12,
        "reviewer_id": 14,
        "product_id": 248,
        "title": "Thanks!",
        "text": "It's always a pleasure hearing positive feedback from users.",
        "parent_review": 11
      }
    },
    "upvotes": {
      "34": {
        "id": 34,
        "user_id": 12,
        "upvotable_id": 43,
        "upvotable_type": "Comment"
      },
      "35": {
        "id": 35,
        "user_id": 23,
        "upvotable_id": 474,
        "upvotable_type": "Product"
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
    "products_topics": {
      "4": {
        "id": 4,
        "product_id": 3,
        "topic_id": 4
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