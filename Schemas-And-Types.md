## `getSchema`

Map types:

```js
{
   type: "map",
   keys: {
     name: MaybeString
     id: MaybeNumber
   }
}
```

List Types

```
{
  type: "list",
  values: String
  keys: {
    count: Number
  }
}
```


## Basic Types

- [Reflect.convert](https://canjs.com/doc/can-reflect.convert.html)


```js
{
  [can.isMember](value){
     return // if `value` is an instance of the type
  }
  [can.new](value) {
     return // make an instance of the type given value
  }
  [can.serialize](value) {
     return // an JSON.stringify() representation of the instance
  }
}
```






```

```