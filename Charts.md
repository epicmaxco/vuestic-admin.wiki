You can add a nice charts! We are using `vue-chartjs`.
```
<vuestic-chart v-bind:data="chartData" :options="chartOptions" type="vertical-bar"></vuestic-chart>
```
> **data**: _Object_ -- Set of your data to display   
> **options**: _Object_  -- Options of your chart   
> **type**: _String_  -- Type of chart. `vuestic-chart` supports different types of charts: `vertical-bar`, `horizontal-bar`, `line`, `pie`, `donut` and `bubble`.  

For more information and customization see [vue-chartjs docs](http://vue-chartjs.org/#/home)!  
[Find DEMOs here!](http://vuestic.epicmax.co/#/statistics/charts)