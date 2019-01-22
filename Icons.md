```html
<va-icon 
 large
 icon="iconicstroke iconicstroke-info" 
 color="info"
/>

<va-icon 
 icon="glyphicon glyphicon-glass" 
 fixed-width :rotation="45" 
/>

<va-icon 
 icon="glyphicon glyphicon-glass" 
 color="danger" :size="60"
/>
```

**Props**
* `icon` - String - use this property to set the class of icon from chosen iconset (f.e. Font Awesome, Maki, Entypo, etc.)
* `small` - Boolean - use `v-bind:small="true"` to set small size of icon
* `large` - Boolean - use `v-bind:large="true"` to set large size of icon 
* `size` - String | Number - use this property to set your own size of icon
* `fixedWidth` - Boolean - use this property to set the vertical alignment to the icon
* `rotation` - String | Number - use this property to set the rotation degree for icon 
* `color` - String (default: 'success') - use this property to set the color of the icon. We can choose one color from a set of theme colors (primary, secondary, info, error, warning) 

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/ui/icons)