Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Main`

The following routes, define in `App`, will render components as the `Main` div.

* `/`
  * When a user is `not logged in`, displays a splash page explaining the website
  * When a user is `logged in`, displays all available Dogters
* `/users/:username`
  * Shows a User's information
  * If the user is an `Owner`, it will show all `Pending` type `Bookings`
* `/puppies/:puppyId`
  * Shows a Puppy's information
  * Shows all bookings regarding this puppy
  * Allows a user to create a booking