# Crear mensajes

```javascript
let message = {
  'text': 'texto aquí',
  'type': 'tipo',
  'value':true
}
this.$store.dispatch('setMessage',message)
```

# Tipos

Pueden ser:

* success
* info
* error

O colores directamente de vuetify

[Ver referencia aquí](https://vuetifyjs.com/en/framework/colors#material-colors)