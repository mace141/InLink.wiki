## Components
* `Root`
  * `App`
    * `Header`
      * `LeftNavBar`
        * `SearchBar`
      * `RightNavBar`
        * `NavButtons`
        * `UserDropDown`
      * `LoginHeader`
    * `Main`
      * `SplashContent`
      * `Feed`
        * `UserSideBar`
        * `PostsIndex`
          * `PostForm`
          * `PostItem`
            * `PostDetail`
            * `CommentForm`
            * `CommentIndex`
              * `CommentItem`
                * `Like`
                * `ReplyForm`
        * `RightSideBar`
      * `Profile`
        * `User`
          * `UserDetail`
          * `Activity`
          * `ExperienceIndex`
            * `ExperienceItem`
          * `EducationIndex`
            * `EducationItem`
        * `SuggestedConnectionsIndex`
          * `SuggestedConnectionsItem`
      * `Network`
        * `ConnectionsSideBar`
        * `InvitationsIndex`
          * `InvitationsItem`
        * `SuggestedConnectionsIndex`
          * `SuggestedConnectionsItem`
        * `ConnectionsIndex`
          * `ConnectionsItem`
      * `Notifications`
        * `NotificationsIndex`
          * `NotificationsItem`
    * `LoginForm`
    * `SignUp`
      * `LoginForm`
      * `NameForm`
      * `LocationForm`
      * `JobForm`

Maybe duck-type `CommentForm` with `ReplyForm` & `SuggestedConnectionsIndex` with `ConnectionsIndex` instead of two different components for each

## Not Logged In
* `/`
  * `Header`
    * `LoginHeader`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignUp`
    * `LoginForm`
    * `NameForm`
    * `LocationForm`
    * `JobForm` 

## Logged In 
* `Header` and `Main` will always be displayed
* `/feed`
  * `Feed` and descendant components
* `/user/:id`
  * `Profile` and descendant components 
* `/mynetwork`
  * `Network`
    * `ConnectionsSideBar`
    * `InvitationsIndex`
      * `InvitationsItem`
    * `SuggestedConnectionsIndex`
      * `SuggestedConnectionsItem`
* `/mynetwork/myconnections`
  * `ConnectionsIndex`
    * `ConnectionsItem`
* `/notifications`
  * `Notifications` and descendant components