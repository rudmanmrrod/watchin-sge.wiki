# Create Messages

```javascript
let message = {
  'text': 'text here',
  'type': 'type',
  'value':true
}
this.$store.dispatch('setMessage',message)
```

# Types

Can be:

* success
* info
* error

Or vuetify colors:

[See here](https://vuetifyjs.com/en/framework/colors#material-colors)