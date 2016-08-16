You can use define a subset of `NSContraints` in your markdown and OculusReparo will create the constraints when you initially layout your view.

## Basic Use

To center an element in it's parent, simply add `center-y` and `center-x` anchor elements.

```sass
@set amber: #ff9500;
@set green: #4cd964;

view {
    position {
        align: center middle;
        height: 300;
        width: 300;
    }

    background-color: @amber;

    view {
        position {
            height: 100;
            width: 100;
        }

        background-color: @green;

        center-x;
        center-y;
    }
}
```

By default, a constraint will apply to the same anchor points of it's superview.  This will produce the following result:

<p align="center">
  <img src="https://raw.githubusercontent.com/flipbit/oculus-reparo-swifty/master/Assets/Screenshots/auto-layout-centering.png" />
</p>

## Specifying Constants

The following example shows the positioning of an element using the top, bottom, left and right anchors.

```sass
@set amber: #ff9500;
@set green: #4cd964;

view {
    position {
        align: center middle;
        height: 300;
        width: 300;
    }

    background-color: @amber;

    view {
        background-color: @green;

        anchor-top;
        anchor-bottom;
        anchor-left: 100;
        anchor-right: -100;
    }
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/flipbit/oculus-reparo-swifty/master/Assets/Screenshots/auto-layout-anchoring.png" />
</p>

Again, the top and bottom of the inner view is anchored to the superview, but the sides are indented to 100 points by specifying values on the left and right anchors.

## Specifying Anchor Points

You can specify the view, anchor point and constant offset to constrain your view to when defining the anchor.

```sass
@set amber: #ff9500;
@set green: #4cd964;

view {
    position {
        align: center middle;
        height: 200;
        width: 200;
    }

    background-color: @amber;

    view {
        position {
            height: 50;
            width: 50;
        }

        background-color: @green;

        anchor-top { to: @parent.bottom; constant: 25; }
        center-x;
    }
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/flipbit/oculus-reparo-swifty/master/Assets/Screenshots/auto-layout-offset.png" />
</p>

The value value `@parent` refers to the superview.  If another value is specified, there must be a corresponding view with the `id` property set.

Valid values for anchor points are `top`, `bottom`, `left`, `right`, `center-x` and `center-y`.

## Widths and Heights

When using auto layout anchors, if a view has a width or height defined, constraints will be automatically created for these values.  If you don't want this behavior, omit the position element entirely from your markup.

## Example

The example below shows how to nest and position elements using auto layout anchors.

```sass
@set red:   #ff3b30;
@set amber: #ff9500;
@set green: #4cd964;
@set grey:  #8e8e93;

view {
    position {
        height: 260;
    }

    id: outer;
    border-width: 2;
    border-color: @grey;
    corner-radius: 10;

    center-y;
    anchor-left: 10;        /* Fill whole window - width position */
    anchor-right: -10;      /* element is ommitted */

    /* Label - anchored to view bottom */
    label {
        position {
            height: 25;
            width: 300;
        }

        anchor-top { to: @parent.bottom; }
        anchor-left;

        text: Outer;
        text-alignment: left;
        text-color: @grey;
        font-size: 15;
        font-weight: Bold;
    }

    /* Inner view - offset in outer view */
    view {
        position {
            height: 100;
            width: 100;
        }

        id: inner;
        border-width: 2;
        border-color: @grey;
        corner-radius: 10;

        anchor-top: 10;
        anchor-left: 10;

        /* Label - anchored to view bottom */
        label {
            position {
                height: 25;
                width: 150;
            }

            anchor-top { to: @parent.bottom; }
            anchor-left;

            text: Inner;
            text-alignment: left;
            text-color: @grey;
            font-size: 15;
            font-weight: Bold;
        }

        /* Green circle - offset in the inner view */
        view {
            position {
                height: 20;
                width: 20;
            }

            anchor-top: 10;
            anchor-left: 10;

            background-color: @green;
            corner-radius: 10;
        }

        /* Red circle - centered in the inner view */
        view {
            position {
                height: 20;
                width: 20;
            }

            center-x;
            center-y;

            background-color: @red;
            corner-radius: 10;
        }

        /* Amber circle - centered using the outer view */
        view {
            position {
                height: 20;
                width: 20;
            }

            center-x { to: outer; }
            center-y { to: outer.bottom; constant: -20; }

            background-color: @amber;
            corner-radius: 10;
        }
    }
}
```
<p align="center">
  <img src="https://raw.githubusercontent.com/flipbit/oculus-reparo-swifty/master/Assets/Screenshots/auto-layout.png" />
</p>
