
# How to use Page class

## Methods

### PAGE_TO_DISPLAY.displayPage('DEVICE_NAME')
Use this method to display a page when there is nothing on the DOM
(Use for example when the user open the site)

	intro.intro.displayPage('desktop') // Display the intro.intro page

### ACTUAL_PAGE.transitionTo('DEVICE_NAME', NEXT_PAGE)
Use this method to switch from a page to another
(Use for example to switch from a question to another)

	intro.intro.transitionTo('desktop', intro.connexion) // Switch from intro.intro to intro.connexion page

### COME_BACK_PAGE.comeBackTo('DEVICE_NAME)
Use this method to cancel all the navigation and go back to a defined page.
(Use for example when the other device is disconnected, to go back to main menu)

	intro.intro.comeBackTo('desktop') // Cancel everything and display the intro.intro page