Example:
```html
<button>
  Open dropdown
  <vuestic-dropdown v-model="isShown" position="bottom">
    <a class="dropdown-item" href="/home">Home</a>
    <a class="dropdown-item" href="/company">Company</a>
  </vuestic-dropdown>
</button>
```

*Props*:
* **position** - _String_. Could be any of ['top', 'right', 'bottom', 'left'].
* **value** - _Boolean_. Default - false.

Component is a wrapper on top of quasar popup component.