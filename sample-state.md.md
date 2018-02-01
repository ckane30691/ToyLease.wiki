# Sample State

```
{
  entities: {
    toys {
      7: {
        id: 7,
        title: "He-man",
        about: "He-man is the master of the universe",
        image_url: "https://res.cloudinary.com/some_bucket_in_the_cloud/image.png",
        price: 1,
        toy_type: "Action Figure",
        owner_id: 1,
        created_at: "2018-01-31T22:02:40.041Z"
      }
    },
    leasings {
      1 {
        id: 1,
        start_date: "2018-03-06",
        end_date: "2018-03-07",
        lease_duration: 1,
        total_cost_of_lease: 1,
        toy: {
             id: 7
             title: "He-man",
             about: "He-man is the master of the universe",
             image_url: "https://res.cloudinary.com/some_bucket_in_the_cloud/image.png",
             price: 1,
             toy_type: "Action Figure",
             owner_id: 1,
             created_at: "2018-01-31T22:02:40.041Z"
      }
    }
  },
  errors: {
    leasing: ["Start date must come before end date"],
    session: ["Incorrect username/password combination"],
    toy: ["Title cannot be blank"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "Andy",
    }
  }
}
```