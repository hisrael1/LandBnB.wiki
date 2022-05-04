* `/`
    * Splash
    * NavBar
        * `ProfileMenu`
            * When logged in, show notifications, trips, host your home, account profile, and logout
            * When logged out, only show sign in / sign up / demo
    * SearchBar
        * `LocationComponent`
        * `CheckinComponent`
        * `CheckoutComponent`
        * `GuestsComponent`
* `/listings/:city`
    * NavBar
        * `ProfileMenu`
    * `SearchFilterComponent`
    * `MapComponent`
    * `ListingIndex`
        * `ListingIndexItem`
            * `ListingPhotosIndex`
                * `ListingPhotosIndexItem`
* `/listings/:id/` (should I have the word show in here?)
    * `NavBar`
        * `ProfileMenu`
    * `MapComponent`
    * `ListingIndexItem`
        * `ListingPhotosIndex`
            * `ListingPhotosIndexItem`
    * `BookingForm`
    * `CalendarComponent`
    * `ReviewComponent`
* `/users/:id/`
    * `NavBar`
        * `ProfileMenu`
    * `UserProfileComponent` (I plan to include listings inside this component.)
* `/users/:id/edit
    * `NavBar`
        * `ProfileMenu`
    * `EditProfilePhotoForm`
* `/users/:id/bookings`
    * `UserBookingsIndex`
        * `UserBookingsShowIndex`
            * `UserBookingsShowIndexItem`
* `/users/:id/listings`
    * `UserListingsIndex`
        * `UserListingsShowIndex`
            * `UserBookingsShowIndexItem`
* `/bookings`
    * `NavBar`
    * `BookingsIndex`
        * `BookingIndexItem`
_______________________________________________________________________________________

Frontend Organization

* `Root`
    * `App`
        * `NavBar`
        * `SearchBar`
        * `MainComponent`
        * `Footer`

Frontend Routes: 
`/`
* SplashPage
    * `SearchBar`
        * `LocationComponent`
        * `CheckinComponent`
        * `CheckoutComponent`
        * `GuestsComponent`
    * `NavBar`
        * `ProfileMenu`
            * `ProfileMenuIndex`
                * `ProfileMenuIndexItem`
                * When logged out, only show `log in` / `sign up` / `demo` (These aren't components. They are links to front end routes and will just be a part of the index items I think) 
                    * (worry abt this later) When logged in, show notifications, trips, host your home, account profile, and logout
    * Is there anything else I'm missing for the splash page? 
    * How do I deal with images? Do I just toss all these components into a container called splash where I can just write html and style it with css in assets?
    * What about all the other things that come after such as the four cities? Do I need to make a component for that? How would I know if I need to make a component for that?
                
















