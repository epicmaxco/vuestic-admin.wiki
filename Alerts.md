Alerts support `success`, `danger`, `warning` and `info` types.
```html
<vuestic-alert type="info" :withCloseBtn="true">
  <span class="badge badge-pill badge-info">INFO</span>
  This is alert content.
</vuestic-alert>
```  
**Props**
* `type` - String (default: 'success') - type of alert
* `withCloseBtn` - Boolean (default: 'false') - defines necessity to add close button to alert or no

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/extra)