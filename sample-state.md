    {
      entities: {
         posts: {
           1: {
              id: 1,
              image_url: sample_pic_1_url,
              description: "tea for the soul :)",
              posterId: 20,
              commentIds: [1, 2],
              likerIds: [20, 21]
             },
           2: {
              id: 2,
              image_url: sample_pic_2_url,
              description: "use my discount code SPITHOTFIYA for 15% off ~"
              posterId: 21,
              commentIds: [3],
              likerIds: [20, 21, 22]
             }
           },
           users: {
           20: {
              id: 20,
              username: "iroh1"
              authoredPostIds: [1],
              likedPostIds: [1, 2],
              authoredCommentIds: [2],
              followerIds: [21, 22],
              followingIds: [21, 22]
             },
           21: {
              id: 21,
              username: "xXazulababyXx"
              authoredPostIds: [2],
              likedPostIds: [1, 2],
              authoredCommentIds: [1],
              followerIds: [20, 22],
              followingIds: [20, 22]
             },
           22: {
              id: 22,
              username: "MOMO"
              authoredPostIds: [],
              likedPostIds: [2],
              authoredCommentIds: [3],
              followerIds: [20, 21],
              followingIds: [20, 21]
             }
           },
         comments: {
           1: {
              id: 1,
              body: "how's the shop in ba sing se?",
              postId: 1,
              commenterId: 21,
              childrenCommentIds: [2],
              parentCommentId: 
             },
           2: {
              id: 2,
              body: "it's doing wonderfully!",
              postId: 1,
              commenterId: 20,
              parentCommentId: 1,
              childrenCommentIds: []
             },
           3: {
              id: 3,
              description: "brrrrarrrrrprrrr",
              postId: 2,
              commenterId: 22,
              parentCommentId: [],
              childrenCommentIds: []
             }
           }
          },
          ui: {
            loading: true/false
          },
          errors: {
             login: ["Incorrect username/password combination"],
             postForm: ["Image cannot be blank"],
          },
          session: { currentUserId: 20 }
         }   

 

