## Components

* **va-timeline-item** - timeline item
* **va-timeline** - timeline wrapper

Here's the general example:
```html
<va-timeline vertical centered>
  <va-timeline-item active>
    <template slot="before">
      [date]
    </template>
    <template slot="after">
      [some text]
    </template>
  </va-timeline-item>
</va-timeline>
```

### va-timeline
```html
<va-timeline vertical centered>
  <!-- va-timeline-items here -->
</va-timeline>
```

*Props*:
* **vertical** - _Boolean_. Default - false.
* **centered** - _String_. Default - false.

### vuestic-timeline-item

```html
<va-timeline-item active>
  <template slot="before">
    <div class="vuestic-timeline-item__title">Styled title</div>
    <div class="vuestic-timeline-item__description">Styled description</div>
  </template>
  <template slot="after">
    <div class="vuestic-timeline-item__text">Text aligned symmetrically</div>
  </template>
</va-timeline-item>
```

*Props*:
* **active** - _Boolean_. Default - false.