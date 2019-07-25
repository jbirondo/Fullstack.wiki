```{
    entities: {
        users: {
            1: {
                id: 1,
                email: "red@red.com",
                passwordDigest: "..."
                favoriteRestaurants : [2,3,4],
                reviews: [1]
      },
            2: {
                id: 2,
                email: "blue@blue.com",
                passwordDigest: "...",
                favoriteRestaurants: [1,3,5],
                reviews: [2,3,4,5,6,7,8,9,10]
      },
            3: {
                id: 3,
                email: "green@green.com",
                passwordDigest: "...",
                favoriteRestaurants: [4]
                reviews: []
      }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Yellow Omakase",
                capacity: 12,
                reseverations: [10, 11],
                userReviews: [11]
                        
      },
            2: {
                id: 25,
                name: "Purple Asadero",
                capacity: 60,
                reseverations: [12],
                userReviews: [3]
            }
        },
        reseverations: {
            10: {
                userId: 1,
                restaurantId: 1,
                partySize: 4
      },
            11: {
                userId: 2,
                restaurantId: 1,
                partySize: 2
      },
            12: {
                userId: 3,
                restaurantId: 2,
                partySize: 40
      },
        ratings: {
            3: {
                userId: 1;
                restaurantId: 3,
                rating: 5 
            }
            4: {
                userId: 2;
                restaurantId: 4;
                rating: 4
            }
        }
        reviews: {
            6: {
                userId: 1;
                restaurantId: 3,
                body: "Best bathroom"
            }
            7: {
                userId:4;
                restaurantId: 2,
                body: "There were no plates"
            }
        }
        favorites: {
            8: {
                userId: 13,
                restaurantId: 13
            }
            2: {
                userId: 2;
                restaurantId: 2
            }
        }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reviewBody: ["Body cannot be blank"],
  },
    session: { currentUserId: 25 }
}
```