You able to use wonderful and simple chat!
```html
<vuestic-chat v-model="chatMessages" :height="10rem"></vuestic-chat>

chatMessages: [
  {
    text: 'Hello! Are you busy?', // Text of message
    yours: false // Indicates if this message from you
  },
  {
    text: 'Hi. For you - I'm busy forever...',
    yours: true
  }
],
```
> **height**: _String_ -- ( default: '20rem' ) Set height of chat container  

[Find DEMOs here!](http://vuestic.epicmax.co/#/extra)