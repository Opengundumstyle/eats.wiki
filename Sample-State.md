```
   {
     entities:{
        Businesses:{
                1:{ 
                    id: 1,
                    title: 'Popeyes',
                    rating: 4,
                    categories: 'fried chicken',
                    price: '$',
                    hours: '10am - 11pm',
                    address:"125 gary st, san francisco, CA 94560",
                    geolocation: '-122.399089,37.797476',
                    top_Review:'I love eating greasy ass stuff',
                    phone: '415-888-8888',
                    website: 'popeyes.com',
                    email: null
                 },
                2:{
                    id: 2,
                    title: 'Jolibee',
                    rating: 5,
                    categories: 'fried chicken',
                    price:'$',
                    hours: '10am - 6pm' ,
                    top_Review:'This is better than popeyes ',
                    phone: '415-666-6666',
                    website:'jolibee.com',
                    email: null
                    },

                3:{
                    id: 3,
                    title: 'KFC',
                    rating: 5,
                    categories: 'fried chicken',
                    price:$,
                    hours: '10am - 6pm' ,
                    top_Review:'This is better than popeyes ',
                    phone: '415-666-6666',
                    email: 'kfc@email.com'
                    }
               } , 

          Users:{
                  1:{
                     id:1,
                     username:'Brian666',
                     email: 'brian666@gmail.com',
                     reviews:[1,2,3]
                   },
                 2:{
                    id:2,
                    username:'Foodie234',
                    email: 'stella58@gmail.com',
                    reviews:[4,6,12]
                    },
             },
        
        
         reviews:{
                    1:{
                        id: 1,
                        userId:1,
                        body: 'my expereince at this restaurant lasted for about two seconds.I went in masked them if they have meatballs and the waiter smirked at me,yelled "you cant meet these balls!"',
                        BusinessId: 2,
                      // image
                    },
                    2:{
                        id: 2,
                        userId:2,
                        body: 'Service was amazing, food was more amazing. Recommend the pot stickers, marufuku pork bun and ramen. Expect a wait of 30-45, but definitely worth it as you can walk around the Japan center and browse other stores.',
                        BusinessId: 8
                        },
                    3:{
                         id: 3,
                         userId:3,
                         body: 'This restaurant has some amazing solid dumplings - I just wish I could try more items off their menu!  My friend and I came here for a late lunch since we really wanted to try their dumplings. We ordered their Pan Fried Pork Buns and their Steamed Pork Dumplings. Both dishes were so tasty and juicy - the pan fried dumplings had a perfect crunchy bottom. I would definitely not hesitate to come back here again. Service here was so friendly and attentive despite a full house.',
                         BusinessId: 101
                        },
                   },
             },
  errors:{
      login: ["Incorrect username/password combination"],
      searchBar: ["search cannot be blank"],
           },
   ui: {
    loading: true/false,
    modal: true/false
   },
    session: { 
       loggedIN:true
       currentUserId: 25 }
    }

```