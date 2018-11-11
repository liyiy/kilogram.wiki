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
     * PostIndex - all posts from people user follows
       * PostIndexItem - individual post
         * CommentIndex - all comments for individual post
           * CommentIndexItem - individual comment for 
             * CommentForm - create new comment for post 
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

    