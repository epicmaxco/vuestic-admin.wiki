```html
<button class="btn btn-success" @click="showModal()">
    Open Modal
</button>

<modal :show.sync="show" v-bind:small="true" v-bind:force="true" ref="modal" :cancelClass="'none'" :okText="'CLOSE'">
  <div slot="title">Static Modal</div>
  <div>
    Modal Content
  </div>
</modal>
```

```javascript
import Modal from '/vuestic-components/vuestic-modal/VuesticModal'
export default {
  name: 'modals',
  components: {
    Modal
  },
  methods: {
    showModal () {
      this.$refs.modal.open() // $refs property name same as in ref="modal"
    }
  }
  // ...
}
```
> **transition**: _String_ -- ( default: 'modal' )  
> **small**: _Boolean_ -- ( default: 'false' ) Use `v-bind:small="true"` to set small size of modal  
> **large**: _Boolean_ -- ( default: 'false' ) Use `v-bind:large="true"` to set large size of modal  
> **force**: _Boolean_ -- ( default: 'false' ) Use `v-bind:force="true"` to dissallow backdrop click  
> **okText**: _String_ -- ( default: 'CONFIRM' ) Use `:okText="'Some Text Here'"` to set text in confirm button  
> **cancelText**: _String_ -- ( default: 'CANCEL' ) Use `:cancelText="'Some Text Here'"` to set text in cancel button  
> **okClass**: _String_ -- ( default: 'btn btn-primary' ) Use `:okClass="'custom-class'"` to add prefered class to submit button  
> **cancelClass**: _String_ -- ( default: 'btn btn-secondary' ) Use `:cancelClass="'custom-class'"` to add prefered class to cancel button  

[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/ui/modals)