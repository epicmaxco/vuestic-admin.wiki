You can add nice charts! We are using `vue-chartjs`.
```html
<vuestic-chart v-bind:data="chartData" :options="chartOptions" type="vertical-bar"></vuestic-chart>

<script>
// default common options
export default {
  legend: {
    position: 'bottom',
    labels: {
      fontColor: palette.fontColor,
      fontFamily: 'sans-serif',
      fontSize: 14,
      padding: 20,
      usePointStyle: true
    }
  },
  tooltips: {
    bodyFontSize: 14,
    bodyFontFamily: 'sans-serif'
  },
  responsive: true,
  maintainAspectRatio: false
}
// example of data
let chartData = {
  labels: ['January', 'February'],
  datasets: [
    {
      label: 'GitHub Commits',
      backgroundColor: '#f87979',
      data: [40, 20]
    }
  ]
}
</script>
```
> **data**: _Object_ -- Set of your data to display: [more data examples](http://vue-chartjs.org/#/home?id=examples)    
> **options**: _Object_  -- Options of your chart: [more options](http://vue-chartjs.org/#/home?id=props)  
> **type**: _String_  -- Type of chart. `vuestic-chart` supports different types of charts: `vertical-bar`, `horizontal-bar`, `line`, `pie`, `donut` and `bubble`. 

## Reactive data 
* *if you want chart data to be reactive, you have to reassign it from parent via [Object.assign](http://vue-chartjs.org/#/home?id=reactive-data).* 
* *Watcher is not deep.*


For more information and customization see [vue-chartjs docs](http://vue-chartjs.org/#/home)!  
[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/statistics/charts)