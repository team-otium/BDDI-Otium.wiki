## 1. Create a js file in /public/views
Go to /public/views folder and create a js file with the name of page.

## 2. Copy and past this template

    /**
	 * MOBILE
	 */

	 // The html (without section)
	 mobile_html = 
	 `
	    
	 `
 
	  // All listeners, one variable per listener
	 mobile_listener1 = ["selector", "type", () => {
 
	 }]
 
	 mobile_listener2 = ["selector", "type", () => {
 
	 }]
	 /** And more... */
 
	 // Socket on
	 mobile_socketOn1 = ["name", () => {
 
	 }]
 
	 // Script to be executed when the page is displayed
	 mobile_script = () => {
     
	 }
 
	 // Name of the transitions classes [when he leave, when he arrive]
	 mobile_transition = ["out", "in"]
 
	 /**
	  * DESKTOP
	  */
 
	 desktop_html = 
	 `

	 `
 
	 desktop_listener1 = ["selector", "type", () => {
 
	 }]
 
	 desktop_listener2 = ["selector", "type", () => {
 
	 }]
	 
	 desktop_socketOn1 = ["name", () => {
 
	 }]
 
	 desktop_script = () => {
 
	 }
 
	 desktop_transition = ["out", "in"]
 
	 /**
	  * Export
	  */
 
	q1_mobile = {
	    html: mobile_html,
	    listeners: [],
	    socketOn: [],
	    script: mobile_script,
	    transitions: mobile_transition,
	}
 
	q1_desktop = {
	     html: desktop_html,
	     listeners: [],
	     socketOn: [],
	     script: desktop_script,
	     transitions: desktop_transition,
	}

### DEVICE_html :
All the html content of the page. Use ` to enter multiple line without concatenation :

	`

	`

	

### DEVICE_listenerN :
 Create as much as needed. For each listener on the page, create an array as the following template : 

	["CSS_SELECTOR", "EVENT_TYPE", () => {
		CODE YOUR FUNCTION HERE
	}]

### DEVICE_socketOnN :
 Create as much as needed. For each socket listener on the page, create an array as the following template :

	["NAME_OF_THE_LISTENER", () => {
		PUT THE FUNCTION HERE
	}]

### DEVICE_script :
Put here all the script that need to be launch at the arrival of the page on the DOM :

	() => {
		PUT YOUR BEGINNING SCRIPT HERE
	}

### DEVICE_transition :
Name of the classes used when the page leave and arrive on the dom.

	["NAME_OF_CLASS_OUT", "NAME_OF_CLASS_IN"]

### PAGE_NAME_DEVICE :
Export all the previous var.

	PAGE_NAME_DEVICE = {
	     html: DEVICE_html,
	     listeners: [PUT ALL THE LISTENERS THAT YOU NEED],
	     socketOn: [PUT ALL THE SOCKET LISTENER THAT YOU NEED],
	     script: DEVICE_script,
	     transitions: DEVICE_transition,
	 }

Make this things for desktop and mobile

## 3. Create the page
Go to public/views/arborescence.js and create a new page with your two export var :

	PAGE_NAME : new Page(PAGE_NAME_desktop, PAGE_NAME_mobile, "PAGE_NAME"),

The 1st attribut is the object related to the desktop
The 2nd attribut is the object related to the mobile
The 3rd is the id name of the < section> element

## 4. Import script in mobile/index.html and desktop/index.html
Go to each index.html and export the new js script of the page :

	<script  src="/views/PARENT_DIRECTORY/PAGE_NAME.js"></script>