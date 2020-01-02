## `sample state`
```
{
   entities: {
     users: {
       1: {
           id: 1,
           username: newathlete,
           friendIds: [2],
           routeIds: [4]
       },
       2: {
           id: 2,
           username: runnerdude,
           friendIds: [1],
           routeIds: []
       }
     },

     routes: {
         4:{
             id: 4,
             userId: 1,
             title: 'Bay Area fav run',
             time: null,
             miles: 6.2,
             coordData: [[-122.48369693756104, 37.83381888486939],
                [-122.48348236083984, 37.83317489144141],
                [-122.48610019683838, 37.82880236636284],
                [-122.48695850372314, 37.82931081282506],
                [-122.48700141906738, 37.83080223556934]]
         }
        },
    
   comments: {
       3: {
           id: 3,
           routeId: 4,
           userId: 2,
           content: 'Nice route! will have to try'
       }
   }

   session: {
     currentUserId: 4
   },

   ui: {
     errors: {
        login: ['Incorrect login credentials'],
        routeForm: ['Title text required'],
        commentForm: ['Comment cannot be blank']
     }
   }

}
```