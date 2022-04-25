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
* `/listings/:id/` (should I have show in here?)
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



