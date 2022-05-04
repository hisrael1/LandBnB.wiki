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
                * `ProfileMenuIndexItem (`log in`, `sign up`, `host your home`
                * When logged out, only show `log in` / `sign up` / `demo`
                    * (worry abt this later) When logged in, show notifications, trips, host your home, account profile, and logout
    * Is there anything else I'm missing for the splash page? 
                
















