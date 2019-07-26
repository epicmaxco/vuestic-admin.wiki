We are using `v-tooltip`.
```html
<v-popover>
  <!-- This will be the popover target (for the events and position) -->
  <button>Click me</button>
  <!-- This will be the content of the popover -->
  <MyAwesomeComponent slot="popover"/>
</v-popover>
```
**Props**
* `open` - Boolean
```html
<v-popover>
  <button>Click me</button>

  <template slot="popover">
    <a v-close-popover>Close</a>
  </template>
</v-popover>
```
* `disabled` - Boolean - on mobile, you can disable the tooltips with the VTooltip.enabled property
```html
<v-popover :disabled="isDisabled"></v-popover>
```
```html
data () {
  return {
    isDisabled: true,
  }
}
```
* `placement` - String - place, where tooltip text is situated.
```html
        topTooltipOptions: {
          content: 'Top tooltip text',
          placement: 'top'
        }
```
* `popoverClass` - String | Array
* `autoHide` - Boolean - automatically close the tooltip on mouseover. To disable this, set the autoHide option to false.
```html
VTooltip.options.autoHide = false
```

Find more information see [v-tooltip docs](https://github.com/Akryum/v-tooltip)!