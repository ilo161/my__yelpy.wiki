 * ```/```
   * ``Splash``
 * `/signup`
   * `SignUpForm`
 * `/login`
   * `SessionForm`
 * `/user/:userId`   (real site has /user_details?userid = XYZ123)
   * `ProfilePageComponent`
   * `ProfileBadgeComponent`
   * `ReviewsIndex`
      * `ReviewsIndexDetail`
   * `ProfileSidebarComponent`
   * `NotificationsComponent`
   * `RecentActivityComponent`
   * `HeaderSearchBarComponent`
 * `/businesses`
   * `BusinessIndex`
 * `/businesses/:businessId`
   * `BusinessShowComponent` (Write a Review Redirect Button Here)
   * `HeaderSearchBarComponent`
   * `BusinessSlideShowComponent` (??)
   * `SideBarDetails`
   * `OtherConsiderationsComponent`
   * `AmenitiesDetailComponent`
   * `MessageFromOwnerComponent`
   * `QuestionsFromCommunityComponent`
   * `ExistingReviewsComponent/RecommendedReviewComponent`
      * `Any unfinished reviews by user goes here at top level`
 * `/writeaReview/businesses/businessId` (a 'biz' alias is used here.. how to?)
   * `YelpHeaderComponent`
   * `RecentReviewsComponent`
   * `ReviewForm`
 * `/reviews/:reviewId`
   * `ReviewShow`
 * `/reviews/:reviewId/edit`
   * `ReviewForm`