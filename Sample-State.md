```
{
  entities: {
    reviews: {
      12: {
        id: 12,
        body: "April took great care of my dogs. I highly recommend her!!!",
        authorId: 15,
      },
      25: {
        id: 25,
        body: "Mike was terrible at taking care of my dogs. I highly do not recommend!!!",
        authorId: 15,
      },
      31: {
        id: 31,
        body: "I didn't know this was a dog sitting website. Zach still took care of my child anyway and it was 
               much cheaper than hiring a baby sitter!",
        authorId: 27,
      }
    },
    users: {
      15: {
        id: 15,
        username: "christie_b",
        authoredReviewIds: [12, 25],        
      },
      27: {
        id: 27,
        username: "bradley_b",
        authoredReviewIds: [31],
      }
    },
    bookings: {
      39: {
        bookerId: 15,
        Id: 12,
      },
      51: {
        likerId: 15,
        reviewId: 31,
      },
      17: {
        likerId: 27,
        reviewId: 25,
      },
    },
    likes: {
      39: {
        likerId: 15,
        reviewId: 12,
      },
      51: {
        likerId: 15,
        reviewId: 31,
      },
      17: {
        likerId: 27,
        reviewId: 25,
      },
    }
  },
  ui: {
    loading: loading GIF or spinner
  },
  errors: {
    login: ["Invalid credentials"],
    reviewForm: ["Cannot leave a blank review"],
  },
  session: { currentUserId: 66 }
}
```