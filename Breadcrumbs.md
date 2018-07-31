Component, that helps to navigate between application pages and shows application structure.

```
<app-breadcrumbs :breadcrumbs="{}"/>
```

Breadcrumbs object contains two properties: root - default breadcrumbs state, routes - other possible states.

Each breadcrumbs state is an object with following properties:

* **path**: _String_  - name of route
* **displayName**: _String_ - name, which shows in app
* **disabled**: _Boolean_ - possibility to click on displayed name in order to redirect to other page
* **children**: _Array_ - states, that depend on current state 
