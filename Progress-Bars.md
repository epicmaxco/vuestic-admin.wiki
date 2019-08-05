We have two types of progress bars:
* **[`va-progress-bar`]** - horizontal progress bar.
* **[`va-progress-circle`]**

```html
<va-progress-bar 
 :value="35" 
 color="warning"
/>

<va-progress-circle 
 indeterminate 
 color="info"
/>
```  

**Props**
* `value` - Number.
* `indeterminate` - Boolean - if 'indeterminate' is 'true', 'value' prop will be ignored.
* `color` - String  (default: `success`).
* `buffer` - Number (default: 100).

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/statistics/progress-bars)
