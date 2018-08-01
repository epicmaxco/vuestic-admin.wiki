Component, that helps to navigate between application pages and shows application structure.

Breadcrumbs is composed of 2 components:
* **[`app-breadcrumbs`](https://github.com/epicmaxco/vuestic-admin/tree/master/src/components/admin/app-breadcrumbs/AppBreadcrumbs.vue)** - contains breadcrumbs functionality.
* **[`vuestic-breadcrumbs`](https://github.com/epicmaxco/vuestic-admin/tree/master/src/vuestic-theme/vuestic-components/vuestic-breadcrumbs/VuesticBreadcrumbs.vue)** - contains breadcrumbs view and necessary styles.

```html
<app-breadcrumbs :breadcrumbs=""/>
```

**Props**
* `breadcrumbs` - Object - app configuration object.

Breadcrumbs [`object`](https://github.com/epicmaxco/vuestic-admin/tree/master/src/components/admin/app-breadcrumbs/Breadcrumbs.js) contains two properties: root - default breadcrumbs state, routes - other possible states.

Each breadcrumbs state is an object with following properties:

* **path**: _String_  - name of route
* **displayName**: _String_ - name, which shows in app
* **disabled**: _Boolean_ - possibility to click on displayed name in order to redirect to other page
* **children**: _Array_ - states, that depend on current state 


```html
<vuestic-breadcrumbs :breadcrumbs="" :current-path=""/>
```

**Props**
* `breadcrumbs` - Object - pre-transformed configuration object.
* `current-path` - String - default route path.
