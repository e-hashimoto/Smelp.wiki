```js
store = {
    session: {},
    gymDetails: {
        gymId: {
            gymBody,
            user: {userData for gym owner},
        }
    },
    gyms: {
        gymId: {
            gymData,
            user: {userData for gym owner},
            reviews: {
                reviewId: {
                    reviewBody,
                    user: {userData of author}
                }
            }
        }
    },
    brands: {
        brandId: {
            brandBody,
            country
        }
    },
    athletes: {
        athleteId: {
            atheleteBody
        }
    },
    rackets: {
        racketId: {
            racketBody
        }
    }
}
```
