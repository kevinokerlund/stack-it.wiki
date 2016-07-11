**MultiPlex** allows you to create a multiple select list that passes selected values from one list to another. MultiPlex provides the tools needed to create filtered out entries, sorting, disabled entries, and actions based on events, and a few other things that will be talked about in the documentation. All of the styling work belongs to the developer as this is a functionality plugin.

## Files
* `/main/app/html/js/modules/Multiplex.js`
* `/main/app/html/css/modules/Multiplex.mod.css`

## Usage
The following markup builds a basic MultiPlex box. The id is needed to get things going with the JavaScript. 

```html
<div class="Multiplex">
    <ul id="plex1" class="Multiplex__list"></ul>
</div>
```

You will need a data object to work with:

```javascript
var data = [
    {name: 'Xavier'},
    {name: 'Sarah'},
    {name: 'Andrew'},
    {name: 'Tyler'}
];
```

And you will need to instantiate the MultiPlex's.
> **NOTE** All of the instantiation options were included in this JavaScript example. This is for documentation purposes.

```javascript
var plex1 = new Multiplex('#plex1', data, {
	template: function (obj) {
		return {
			standard: '!*name*!',
			selected: 'Selected: !*name*!',
			disabled: 'Disabled: !*name*!'
		};
	},
	sort: function (a, b) {
		if (a.name < b.name) return -1;
		if (a.name > b.name) return 1;
		return 0;
	},
	disable: [{
		name: 'Sarah',
		where: function (obj) {
			if (obj.name == 'Sarah') {
				return true;
			}
		}
	}],
	filter: [{
		name: 'Tyler',
		where: function (obj) {
			if (obj.name == 'Tyler') {
				return true;
			}
		}
	}]
});
```

### Instance based methods:

The following are methods that are used on a current instance of MultiPlex.

***

#### `.add(data)`
This method allows you to add more data on the fly. The data should be formatted exactly as the data that is already in the plex instance.

This method can also be used to add data to a plex instance that does not currently have any data and needs to be added at a later time.

**Example:**
```javascript
plex1.add([{name: 'William'}])
```

***

#### `.isEmpty()`
Returns a boolean `true` / `false` that specifies whether or not there are any visible items (including disabled entries, but not filtered) left in the MultiPlex.

**Example:**
```javascript
if (plex1.isEmpty()) {
}
```

***

#### `.give(instanceOfPlex, [type])`

* `instanceOfPlex` is a different instance of multiplex that will receive the currently selected values in the current plex.
* `type` is optional. If is is specified, it only accepts the string `all`. If `all` is specified, the multiplex instance will pass ALL of the entries regardless of what is currently selected.

**Example:**
```javascript
plex1.give(plex2) // only passes the currently selected items

// OR another possibility

plex1.give(plex2, 'all')
```

***

#### `.clearSelected()`
Deselects the currently selected items in the MultiPlex

**Example:**

```javascript
plex1.clearSelected()
```

***

#### `.addFilter(filters)`
The arguments `filters` is an array of objects. Even if you are creating 1 new filter, it must still be an object in an array. A filter is given a `name`, and a `where`. The current object from the original `data` is passed to the `where` function so that conditionals may be ran on it.

Adding a filter will REMOVE the item from the DOM. Items that are filtered are NOT visible to the user.

This filter function can be used at any time to add more filters. It can also replace the `filters` object on the instantiation object.

> NOTE: using this method will cause a redraw of the mutliplex instance since it has to apply the filters.

**Example:**

```javascript
plex1.addFilter([{
    name: 'Jonny',
    where: function (obj) {
        if (obj.name == 'Jonny') {
            return true; // return true to filter out
        }
    }
    // Add more objects of filters if you like
}])
```

***

#### `removeFilter(filterNames)`
The argument `filterNames` is an array of strings containing the names of the filters that have already been created in the past. Even if you are removing 1 filter, you must still place that filter name in an array.

**Example:**
```javascript
plex1.removeFilter(['Jonny'])
```

> NOTE: using this method will cause a redraw of the mutliplex instance since it has to undo the filters.

***

#### `.addDisable(disables)`
The arguments `disables` is an array of objects. Even if you are creating 1 new disabler, it must still be an object in an array. A disabler is given a `name`, and a `where`. The current object from the original `data` is passed to the `where` function so that conditionals may be ran on it.

Adding a disabler will NOT REMOVE the item from the DOM. It will still be visible. However, it cannot be selected by the user, or moved with the method `give`.

This disable option can be used at any time to add more disablers. It can also replace the `disable` object on the instantiation object.

> NOTE: using this method will cause a redraw of the mutliplex instance since it has to apply the disablers.

**Example:**

```javascript
plex1.addDisable([{
    name: 'Ronald',
    where: function (obj) {
        if (obj.name == 'Jonny') {
            return true; // return true to disable
        }
    }
    // Add more objects of disablers if you like
}])
```

***

#### `removeDisable(disablerNames)`
The argument `disablerNames` is an array of strings containing the names of the disablers that have already been created in the past. Even if you are removing 1 disabler, you must still place that disable name in an array.

**Example:**
```javascript
plex1.removeDisable(['Ronald'])
```

> NOTE: using this method will cause a redraw of the mutliplex instance since it has to undo the disabler.