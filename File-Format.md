Oculus Reparo uses a simple markup format to create view hierarchies in UIKit.

##Basics

Files are comprised of lines and sections.  Lines can contain a key, value and optionally a set of directives.

````sass
/* Comments in blocks */
text: "Hello World";


/* Dynamically set the font size */
font-size: 17			@if device-type:ipad;		// if iPad...
font-size: 15			@if !device-type:ipad;		// ...if not an iPad
````

Sections contain lines and other sections.  This allows you to build up a view hierarchy.

````sass
button {
	position {
		height: 100;
		width: 100;
	}

	snap-left: 20;			// Auto-layout constraints
	snap-top: 20;

	title: Sign In;
	title-color: #f00;

	image {
		position {
			height: 44;
			width: 44;			
		}

		center-x;
		center-y: 50;

		image-bundle: "SignIn@2x";
		tint-color: #f00;

		!user-interaction-enabled;
	}
}
````

###String Values

Strings can be unquoted, or quoted using single or double quotes.

````sass
button {
	title:     Hello World    ;	    /* Whitespace is trimmed   */
	title: "   Hello World   ";		/* Whitespace is preserved */
}
````

###Boolean Values

Boolean values can be set explicitly, or shortcuts are provided to simplify layout files.

````sass
view {
	user-interaction-enabled: true;			/* Enable user interaction */
	user-interaction-enabled: false;		/* Disable user interaction */
	user-interaction-enabled;				/* Defaults to true */
	!user-interaction-enabled;				/* Bang operator sets value to false */
}
````

