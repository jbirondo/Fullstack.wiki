```{
    entities: {
        users: {
            1: {
                id: 1,
                email: "red@red.com",
                password_digest: "..."
                favorite_restaurants : [2,3,4],
                reviews: [1]
      },
            2: {
                id: 2,
                email: "blue@blue.com",
                password_digest: "...",
                favorite_restaurants: [1,3,5],
                reviews: [2,3,4,5,6,7,8,9,10]
      },
            3: {
                id: 3,
                email: "green@green.com",
                password_digest: "...",
                favorite_restaurants: [4]
                reviews: []
      }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Yellow Omakase",
                capacity: 12,
                reseverations: [10, 11],
                user_reviews: [11]
                        
      },
            2: {
                id: 25,
                name: "Purple Asadero",
                capacity: 60,
                reseverations: [12],
                user_reviews: [3]
            }
        },
        reseverations: {
            10: {
                user_id: 1,
                restaurant_id: 1,
                party_size: 4
      },
            11: {
                user_id: 2,
                restaurant_id: 1,
                party_size: 2
      },
            12: {
                user_id: 3,
                restaurant_id: 2,
                party_size: 40
      },
        ratings: {
            3: {
                user_id: 1;
                restaurant_id: 3,
                rating: 5 
            }
            4: {
                user_id: 2;
                restaurant_id: 4;
                rating: 4
            }
        }
        reviews: {
            6: {
                user_id: 1;
                restaurant_id: 3,
                body: "Best bathroom"
            }
            7: {
                user_id:4;
                restaurant_id: 2,
                body: "There were no plates"
            }
        }
        favorites: {
            8: {
                user_id: 13,
                restaurant_id: 13
            }
            2: {
                user_id: 2;
                restaurant_id: 2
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