Frontend Routes 
Components: 
*    `Root`
     * App 
       * NavBar
       * Post 
Routes:
* `/`
    * Home Page
* `/login`
    * SessionForm
* `/signup`
    * SessionForm 
* `/feed`
     * PostIndex - all posts from accounts user follows
       * PostIndexItem - individual post
         * CommentIndex - all comments for individual post
           * CommentIndexItem - individual comment for 
             * CommentForm - create new comment for post 
* `/explore`
    * PostIndex - all posts 
* `/username`
    * ProfileComponent 
    * PostIndex 
       * PostIndexItem 
* `/posts/new`
    * PostForm 
* `/posts/:postId`
    * PostShow
* `/posts/:postId/edit`
    * PostForm 

    