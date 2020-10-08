 # Front-End Routes

* `/`
   *`Splash`
* `/signup`
   * SessionForm
* `/login`
   * SessionForm
* `/users/:userId`
   * ProfileComponent
      * ProjectIndex
         ProjectIndexItem
* `/projects/new`
   * ProjectForm
* Project Show Page:`/projects/:projectId/description`
   * ProjectIndexItem
* Project Community Page:`/projects/:projectId/community`
   * ProjectIndexItem
      * CommunityComponent
* Project Updates Page:`/projects/:projectId/updates`
   * ProjectIndexItem
      * UpdatesComponent
* Project FAQ Page:`/projects/:projectId/faq`
   * ProjectIndexItem
      * FaqComponent
* Products by Category:`/discover/categories/:categoryName`
   * CateogoryComponent
* Products by Trending Products:`/discover/popular`
   * TrendingComponent

