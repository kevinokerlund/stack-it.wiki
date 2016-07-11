# Anything Dropdown

The **"Anything Dropdown"** is a simple dropdown that allows you to specify any type of UI elements. The most common type of application would be icons. However, it should be noted that this is only a show/hide type of dropdown, and the implementation of it is UP TO YOU. This dropdown just provides the functionality required for "click to show/hide" the dropdown selection.

## Files

There are two files that are needed for it to be usable:

* `/main/ui-src/js/_modules/AnythingDropdown.mod.js`
* `/main/ui-src/css/_modules/AnythingDropdown.mod.styl`

Generally, they should be `imported` into your feature.

i.e.
```javascript
import '../_modules/AnythingDropdown.mod';
```
```stylus
@require '../_modules/AnythingDropdown.mod';
```

## Usage

The following markup is the starting point:

```html
<div class="Anything-dropdown">

    <!-- Trigger -->
    <div class="Anything-dropdown__trigger" onclick="AnythingDropdown.toggle(this)">
        <!-- Trigger content goes here -->
    </div>

    <!-- Dropdown -->
    <div class="Anything-dropdown__content">
        <!-- Dropdown content goes here -->
    </div>
</div>
```

> **WARNING**
> The HTML above is intended to always exist. It is highly recommended that you do **NOT** modify the HTML of the above.

As stated previously, this provides the base functionality to open/close the dropdown. The HTML above corresponds to the dropdown in this fashion:

![](https://company.bamboohr.com/images/documentation/anything-dropdown/trigger-content.png)

#### A more thorough example:

```html
<div class="Anything-dropdown">

    <!-- Trigger -->
    <div class="Anything-dropdown__trigger" onclick="AnythingDropdown.toggle(this)">
        <div class="YOUR-COLORED-BOX red"></div>
    </div>

    <!-- Dropdown -->
    <div class="Anything-dropdown__content">
        <div class="YOUR-COLORED-BOX-CONTAINER">
            <div class="YOUR-COLORED-BOX red" onclick="chooseThisColor(this, 'red')"></div>
            <div class="YOUR-COLORED-BOX green" onclick="chooseThisColor(this, 'green')"></div>
            <div class="YOUR-COLORED-BOX blue" onclick="chooseThisColor(this, 'blue')"></div>
            <div class="YOUR-COLORED-BOX black" onclick="chooseThisColor(this, 'black')"></div>
        </div>
    </div>
</div>
```
**Inside the JavaScript on the page**
```javascript
function chooseThisColor(el, color) {
    AnythingDropdown.changeTriggerContent('<div class="YOUR-COLORED-BOX ' + color + '"></div>');
    // ... maybe set a value in your own form field or something
    // The following line closes the dropdown since clicking inside the dropdown
    // should not normally close the dropdown
    AnythingDropdown.toggle(el);
}
```

> **NOTE**
> The `changeTriggerContent` method, and the `toggle` method **ONLY** apply to the currently opened dropdown. Since there can only be one open Anything dropdown at a time, the methods will not clash with other dropdowns. However, the element being clicked on in the dropdown should be passed to the toggle method since the JavaScript will run up the DOM until it finds the Dropdown Element. This will likely be updated to a more concise API (i.e .open()/.close()) to avoid having to pass any elements whatsoever

**Back to the example**
The new `div` element added with the class of `YOUR-COLORED-BOX-CONTAINER` will be the one that you will start to insert markup into, and apply your own CSS.