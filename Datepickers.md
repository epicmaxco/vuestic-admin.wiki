# Date Pickers

```html
<va-date-picker
  mode="multiple"
  :disable="disable"
  v-model="multipleDates"
/>
```

**Props**
* `value` - defines selected date
* `weekDays` - Boolean - use `:weekDays="true"` to add panel with days of week
* `mode` - String (default: 'single') - use this property to set datepicker's mode (`single`, `multiple`, 'range')
* `enableTime` - Boolean - use `:weekDays="true"` to enable time choosing
* `dateFormat` - String (default: 'Y-m-d') - use this property to set date format
* `disable` - Array - use this property to set array of disabled dates.