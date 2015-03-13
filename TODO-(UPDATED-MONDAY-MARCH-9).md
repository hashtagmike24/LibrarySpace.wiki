### TODO

**TODO:**
* **[Gabriel]** Add Splash Screen (just the logo and app name) before MainActivity
* **[Thao]** Redesign MainActivity to a new display (see wiki page 'The Redesigned MainActivity UI')
* **[Mark]** Add "red text details" to Booking Details (the 15 min message)
* **[Samuel]** Lock CalendarView and only allow [today --> one week] time frame to be selected

**FUTURE TODO (WEDS 3/11/15):**
* Update CalendarView and block out days (within the week) that aren't available
* Update hours to only show available hours
* Make BookingActivity actually reserve rooms

**FUTURE CHECKS AND POSSIBLE ERRORS:**
* By the time the User successfully inputs data for BookingActivity, it is possible that their time slot can be stolen by someone else. Perform a check before submission and inform the user if their time slot got stolen. If it got stolen, inform the User and take them back to the calendar screen they came from (Group, Individual, or Multimedia).
* Handle exception if the CSUSB servers are down
* Handle exception if the User cannot connect

**COMPLETED (arranged by order of completion)**
* **[Greg]** Get font in app and apply to all text
* **[Thao]** Redesign MainActivity to a new display (see wiki page 'The Redesigned MainActivity UI')
* **[Samuel]** Get rid of the top title bar that appears on every screen by using XML and/or style themes (it ruins our layout on emulators and actual devices)
* **[Gabriel]** Create links between all buttons and activities using Intents (use Java and Android API)
* **[Mark]** Create the email popup that shows when you click submitButton in BookingActivity and takes you back to the MainActivity (see UML: displayConfirmationDialog())
* **[Mark]** Pass data between the Activities to allow room, hour, and date information to be available in ConditionsActivity and BookingActivity **[DEPENDENCY: Requires Gabriel's part to be done]**
* **[Greg]** Make ConditionsActivity's bodyText change depending on which Activity came before it (see UML) **[DEPENDENCY: Requires Mark's part to be done]**
* **[Greg]** Get BookingActivity's layout working properly
* Add Deanna's logo to the app's icon.
* **[Thao + Mike]** Get all three calendar screens working properly (i.e. be able to select a day, room, and hour)
* Create checks that catch invalid data entry (i.e. reserving too many hours, missing name or email, etc.)