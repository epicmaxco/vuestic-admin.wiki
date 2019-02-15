# Components

### va-accordion

```html
              <va-accordion>
        <va-collapse>
          <span slot="header"> Expand This Block </span>
          <div slot="body">
            <div>
              Expand first content
            </div>
          </div>
        </va-collapse>
        <va-collapse isBackgroundExists>
          <span slot="header">Accordeon with background</span>
          <div slot="body">
            <div>
              Expand three content
            </div>
          </div>
        </va-collapse>
      </va-accordion>
```  

**Props**
* `expand` - Boolean (default: false) - use this property to allow accordion to expand

### va-collapse

```html
        <va-collapse>
          <span slot="header"> Expand This Block </span>
          <div slot="body">
            <div>
              Expand first content
            </div>
          </div>
        </va-collapse>
```

**Props**
* `value` - Boolean (default: false) - controls the opened/closed state of content
* `isBackgroundExists` - Boolean (default: false) - add background color to collapse content
* `noHeader` - Boolean (default: false) - delete header