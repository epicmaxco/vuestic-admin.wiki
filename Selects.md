# Simple select 
```html
<vuestic-simple-select
     label="Simple select"
     v-model="simpleSelectModel"
     option-key="description"
     v-bind:options="simpleOptions"
     clearable="false">
</vuestic-simple-select>
```

# Mutliselect
```html
<vuestic-multi-select
     label="Mutliselect"
     v-model="multiSelectModel"
     option-key="description"
     v-bind:options="simpleOptions">
</vuestic-multi-select>
```
**Props**

* `label` - String - label of your select
* `v-model` - Array (_String_[] | _Object_[]) - model of your select.
* `option-key` - String - if model is an array of objects, use *option-key* to specify Object field to be used as an option.
* `options` - Array (_String_[]) - if model is an array of objects, use *option-key* to specify Object field to be used as an option.
* `clearable` - Boolean (default - true) - provides cross to unselect value.

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/forms/form-elements)