```
{  
  entities:{  
    users: {  
      1: {  
        id: 1,  
        email: "michaelkim01@email.com",  
        phone_num: "123-456-7890",  
        first_name: "Michael",  
        last_name: "Kim",  
        authoredReviewIds: [1],  
        postedHousingIds: [1]  
      },  
      2: {  
        id: 2,  
        email: "johndoe01@email.com",  
        phone_num: "012-345-6789",  
        first_name: "John",  
        last_name: "Doe",  
        authoredReviewIds: [2],  
        imgUrl: "https://img.images.com/user99/photos/09/10/2020/001"  
      }  
    },  
    housings: {  
      1: {  
        id: 1,  
        name: "Lakeview Terrace in Long Island",  
        host_id: 1,  
        address: "12 Main St. Great Neck, NY 12345",  
        housing_type: "Entire place",  
        bedrooms: 4,  
        beds: 4,  
        baths: 4,  
        guests: 8,  
        price: 450,  
        imgUrl: "https://img.images.com/user45/photos/05/10/2020/023",  
        availabilityForSearchDate: true
      }  
    },  
    reviews: {  
      1: {  
        id: 1,  
        body: "Pleasant stay. Host was attentive.",  
        author_id: 1,  
        housing_id: 2,  
        rating: 5  
      },  
      2: {  
        id: 2,  
        body: "Meh, could be cleaner.",  
        author_id: 2,  
        housing_id: 1,  
        rating: 3  
      }  
    }  
  },  
  errors: {  
    reviewForm: ["Please choose a rating"]  
    reviewForm: ["Review body cannot be blank"]  
  },  
  session: { currentUserId: 1 }  
}
```