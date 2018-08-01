We have a wonderful progress bars for you!
```html
<vuestic-progress-bar type="vertical" ref="vBasic" colorName="warning"></vuestic-progress-bar>

// set duration of animation
this.$refs['vBasic'].$data.valueAnimationInterval = this.valueAnimationInterval

// set current value of progress bar
this.$refs['vBasic'].$data.value = 100
```  
> **ref**: _String_ -- Name of your progress bar in `$refs`  
> **type**: _String_ -- ( default: `horizontal` ) `vertical`, `hirizontal` or `circle` bar.   
> **colorName**: _String_  -- Color name. Supported colors: `primary`, `danger`, `info`, `success`, `warning`, `white`, `black`, `lighterGray`  
> **startColorName**: _String_  -- Color on starts of progress bar. Colors same as  `colorName`  
> **backgroundColorName**: _String_  -- Color of background. Colors same as  `colorName`  

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/statistics/progress-bars)
