### TODO

TODO:
* Create checks that catch invalid data entry (i.e. reserving too many hours, missing name or email, etc.)
* Test thoroughly on multiple emulators and any real devices (if you have any)

COMPLETED (arranged by order of completion)
* **[Samuel]** Get rid of the top title bar that appears on every screen by using XML and/or style themes (it ruins our layout on emulators and actual devices)
* **[Gabriel]** Create links between all buttons and activities using Intents (use Java and Android API)
* **[Mark]** Create the email popup that shows when you click submitButton in BookingActivity and takes you back to the MainActivity (see UML: displayConfirmationDialog())
* **[Mark]** Pass data between the Activities to allow room, hour, and date information to be available in ConditionsActivity and BookingActivity **[DEPENDENCY: Requires Gabriel's part to be done]**
* **[Greg]** Make ConditionsActivity's bodyText change depending on which Activity came before it (see UML) **[DEPENDENCY: Requires Mark's part to be done]**
* **[Greg]** Get BookingActivity's layout working properly
* Add Deanna's logo to the app's icon.
* **[Thao + Mike]** Get all three calendar screens working properly (i.e. be able to select a day, room, and hour)