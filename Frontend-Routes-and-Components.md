`/`
  * Navbar
    * UserDropdown 
    * SearchBar
  * MainContent
    * UserSidebar
      * UserNextEvent
      * UserGroups
      * UserTopics
    * EventIndex
      * EventItem
  * Footer

* `/signup` - SignUpForm (modal)
* `/login` - LogInForm (modal)

`/users/:id` 
  * UserCard
  * UserDetailsEdit
  * UserGroups
  * UserTopics

`/groups/:id`
  * GroupHeader
    * GroupCard
    * GroupNav
      * GroupMemberOptions
  * GroupMain
    * `/`
      * GroupDescription
      * GroupMemberInfo
        * MemberAvatarLink
      * EventIndex
        * EventItem
      * Photos
      * Posts
        * AddPost
        * PostIndex
          * PostIndexItem
    * `/events`
      * GroupEventsAll
        * GroupEventSelector
        * EventIndex
          * EventItem 
    * `/members`
      * GroupMembersAll
        * GroupMembersSelector
          * GroupMemberIndex
            * GroupMemberSearch
            * GroupMemberItem
    * `/posts`
      * Posts
        * AddPost
        * PostIndex
          * PostIndexItem
    


`/groups/:id/events/:id`
  * EventPageHeader
  * EventPageMain
    * EventPageDetails
    * EventPageAttendees
      * EventPageAttendeesDetails
    * EventPagePhotos
    * Posts
      * AddPost
      * PostIndex
        * PostIndexItem
    * EventPageSidebar
      * EventPageGroupButton
      * EventPageSidebarDetails
        * EventMap

`/search`
  * SearchFilters
  * `/search/groups`
    * GroupIndex
      * GroupIndexItem
  * `/search/events`
    * EventIndex
      * EventIndexItem

