Oculus Reparo can create and configure UIView and CALayer objects from configuration files.  The following elements are available dy default:

###UIView Elements

- [UIView](#uiview)
- [UIActivityIndicator](#uiactivityindicator)
- [UIButton](#uibutton)
- [UIImageView](#uiimageview)
- [UILabel](#uilabel)
- [UIScrollView](#uiscrollview)
- [UISlider](#uislider)
- [UITableView](#uitableview)
- [UITextField](#uitextfield)

###CALayer Elements

- [CALayer](#calayer)

Additional and custom UIView and CALayer objects can be defined through extension points.

##UIView

Creates a simple UIView in the view hierarchy.  All descendant UIView objects can set these properties.

````sass
view {
    /* view position */
    position { ... }

    /* properties */
    id: "viewId";
    accessibility-identifier: "view-id";
    background-color: #fff;
    border-color: #f00;
    border-width: 5;
    corner-radius: 10;
    opacity: 0.8;
    clips-to-bounds: true;
    hidden: false;
    user-interaction-enabled: false;
    z-position: 100;
}
````

##UIActivityIndicator

Creates a `UIActivityIndicator` in the view hierarchy.

````sass
spinner {
    color: #fff;
}
````

##UIButton

Creates a `UIButton` in the view hierarchy.

````sass
button {
    font-size: 17;
    font-weight: normal;

    image-bundle: Checkmark;
    tint-color: #f00;
    image-edge-insets: 5 5 5 5;

    title: "Click Me";
    title-color: #f00;
    title-edge-insets: 5 5 5 5;
    text-alignment: center;

    on-touch: MethodName;
}
````

##UIImageView

Creates a `UIImageView` in the view hierarchy.

````sass
image {
    /* Load image from bundle */
    image-bundle: "Profile@1x";

    /* Load image from file */
    image-file: "Profile@2x.png"

    /* Renders image as a template with the given color */
    tint-color: #fff;
}
````

##UILabel

Creates a `UILabel` in the view hierarchy.

````sass
label {
    adjusts-font-size-to-fit-width;
    font-size: 15;
    font-weight: normal;
    lines: 5;
    minimum-scale-factor: 5.0;
    text: "Hello World";
    text-color: #f00;
    text-alignment: center;
}
````
##UIScrollView

Creates a `UIScrollView` in the view hierarchy.

````sass
scroll {
    bounces;
    scroll-enabled;
    !paging-enabled;
    !shows-horizontal-scroll-indicator;
    shows-vertical-scroll-indicator;
    content-width: 100%;
    content-height: 500;
}
````

##UISlider

Creates a `UISlider` in the view hierarchy.

````sass
slider {
    continuous;
    minimum-value: 1;
    maximum-value: 100;
    value: 50;
    thumb-image: "SliderThumb@2x";
    minimum-track-image: "MinimumTrack@2x";
    maximum-track-image: "MaximumTrack@2x";
}
````

##UITableView

Creates a `UITableView` in the view hierarchy.

````sass
table {
    !bounces;
    scroll-enabled;
}
````

##UITextField

Creates a `UITextField` in the view hierarchy.

````sass
text-field {
    auto-capitalization: words;
    auto-correction;
    font-size: 15;
    font-weight: normal;
    keyboard-type: default;
    placeholder: "Enter your name";
    return-key: done;
    !secure-text-entry;
    text: "John Appleseed";
}
````
