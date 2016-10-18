Oculus Reparo can create and configure UIView and CALayer objects from configuration files.  The following elements are available dy default:

###UIView Elements

- [UIView](#uiview)
- [UIButton](#uibutton)

###CALayer Elements

- CALayer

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

###Properties

####`position`

The `position` block defines the views position within the parent `UIView`.  See positioning and Auto-layout.

####`id`

The id field assigns an id to the view.  The id is used to:

* Auto-maps the view onto a model (if the model inherits from `NSObject`)
* Allows the view to be accessed from code (via the `layout.find("id")` method)
* Anchor to other elements if using Autolayout

|             | Value  |
| :---        | :---   |
| Type        | String |
| Required    | No     |
| Default     | Empty  |

####`accessibility-identifier`

Sets the view's [Accessiblity Identifier](https://developer.apple.com/reference/uikit/uiaccessibilityidentification/1623132-accessibilityidentifier) string.

|             | Value  |
| :---        | :---   |
| Type        | String |
| Required    | No     |

####`background-color`

A hex-string definining the view's background color.  By default the background will be transparent.

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |

####`border-color`

A hex-string definining the view's border color.  By default the background will be black.

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |

####`border-width`

A float valye definining the view's border width in points.  By default the border will be 0 width (invisible).

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |

####`corner-radius`

A float value defining the views corner radius.  A corner radius of half the width will produce a circle. By default, the radius is 0 (square corners).

|             | Value     |
| :---        | :---      |
| Type        | Float     |
| Required    | No        |

####`opacity`

A float between 0 (transparent) and 1 (opaque) to define the view's opacity.  This value will apply to all subviews.

|             | Value     |
| :---        | :---      |
| Type        | Float     |
| Required    | No        |
| Default     | `1`       |

####`clips-to-bounds`

Determines whether the view will draw subviews outside of it's frame.

|             | Value     |
| :---        | :---      |
| Type        | Boolean   |
| Required    | No        |
| Default     | `false`   |


####`hidden`

Determines if the view is hidden.

|             | Value     |
| :---        | :---      |
| Type        | Boolean   |
| Required    | No        |
| Default     | `false`   |

####`user-interaction-enabled`

Determines if the user can interact with the view.

|             | Value     |
| :---        | :---      |
| Type        | Boolean   |
| Required    | No        |
| Default     | `false`   |

####`z-position`

An integer value determining the view's z-position (stacking order).  Views with higher values appear over ones with lower values.  This value only effects views at the same level in the view hierarchy - views higher up the in hierarchy will appear over those lower down.

|             | Value     |
| :---        | :---      |
| Type        | Integer   |
| Required    | No        |
| Default     | `0`       |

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

###`font-size`

Sets the font size to use for the button title

|             | Value     |
| :---        | :---      |
| Type        | Float     |
| Required    | No        |
| Default     | `17`      |



###`font-weight`

Sets the font weight to use for the button title

|              | Value                                                                             |
| :---         | :---                                                                              |
| Type         | Font Weight                                                                       |
| Required     | No                                                                                |
| Default      | `regular`                                                                         |
| Valid values | `ultra-light`, `thin`, `light`, `regular`, `medium`, `semi-bold`, `bold`, `heavy` |



###`image-bundle`

Sets the `UIImage` to load from the main bundle for the button image.

|             | Value     |
| :---        | :---      |
| Type        | String    |
| Required    | No        |



###`tint-color`

Sets the tint color for the button image.  If this value is set, then the image is rendered as a template.

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |



###`image-edge-insets`

Sets the insets for the image.

|             | Value          |
| :---        | :---           |
| Type        | `UIEdgeInsets` |
| Required    | No             |
| Default     | `0 0 0 0`      |



###`title`

Sets the title text for the button.

|             | Value     |
| :---        | :---      |
| Type        | String    |
| Required    | No        |



###`title-color`

Sets the text color for the button title.

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |



###`title-edge-insets`

Sets the text color for the button title.

|             | Value     |
| :---        | :---      |
| Type        | Hex Color |
| Required    | No        |



###`text-alignment`

Sets the text alignment of the button title.

|              | Value                                             |
| :---         | :---                                              |
| Type         | 'NSTextAlignment'                                 |
| Required     | No                                                |
| Default      | `center`                                          |
| Valid values | `left`, `center`, `right`, `justified`, `natural` |



###`on-touch`

Sets the Objective C selector to call when the button is touched.

|             | Value     |
| :---        | :---      |
| Type        | String    |
| Required    | No        |
