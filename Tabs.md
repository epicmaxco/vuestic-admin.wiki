Use nice and simle tabs in your dashboard!
```html
<vuestic-tabs class="tabs" :names="['FirstTab', 'SecondTab']">
  <div slot="SecondTab" class="d-flex justify-content-center">
    Second Tab content
  </div>
  <div slot="FirstTab" class="d-flex justify-content-center">
    First Tab content
  </div>
</vuestic-tabs>
```

**Props**
* `names` - Array (_String_[]) - array of tab names in `:names` (add same names in `slot` attributes of your tabs)

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/extra)