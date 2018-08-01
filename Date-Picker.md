# Vuestic date picker

Internally, `vuestic-date-picker` relies on [vue-flatpickr](https://github.com/ankurk91/vue-flatpickr-component) and its api is virtually the same.

```html
<vuestic-date-picker
  v-model="value"
  :config="{mode: 'time'}"
  @on-change="triggerChange()"
/>
```

* **v-model**: _String_  -- Date string
* **options**: _Object_  -- Picker options (for full list check [flapickr options](https://flatpickr.js.org/options/))

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/ui/forms/form-elements)