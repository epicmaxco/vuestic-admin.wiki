# Simple select 
```
<vuestic-simple-select
     label="Simple select"
     v-model="simpleSelectModel"
     v-bind:options="simpleOptions">
</vuestic-simple-select>
```
> **label**: _String_ // Label of your Select  
> **v-model**: _String_  // Model of your select  
> **options**: _String_[]  // Array of options which shows in dropdown  

# Mutliselect
```
<vuestic-multi-select
     label="Mutliselect"
     v-model="multiSelectModel"
     v-bind:options="simpleOptions">
</vuestic-multi-select>
```
> **label**: _String_ -- Label of your Select  
> **v-model**: _String_[]  -- Model of your select  
> **options**: _String_[] -- Array of options which shows in dropdown  

[Find DEMOs here!](http://vuestic.epicmax.co/#/forms/form-elements)