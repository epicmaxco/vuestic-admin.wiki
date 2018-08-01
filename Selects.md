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
> **label**: _String_ -- Label of your Select  
> **v-model**: _String_[] / _Object_[] -- Model of your select  
> **option-key**: _String_ -- If model is an array of objects, use *option-key* to specify Object field to be used as an option  
> **options**: _String_[] -- Array of options which shown in a dropdown  
> **clearable**: _Boolean_ -- default - true. Provides cross to unselect value.

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/forms/form-elements)