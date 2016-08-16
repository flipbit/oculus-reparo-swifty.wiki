You can use define `NSContraints` in your markdown and OculusReparo will create the constraints when you initially layout your view.

To center an element in it's parent, simply add `center-y` and `center-x` elements.

```sass
view {
    position {
       width: 300;
       height: 300;
    }

    view {
    position {
       width: 300;
       height: 300;
    }

        center-x;
        center-y;
    }
}
```