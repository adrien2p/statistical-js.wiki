To provide you with the best performance when using `statistical-js`, this library has implemented a variable cache system to save the last calculations.

This cache is configurable to choose how many methods and calculations can be saved.

### settings

Default settings :

```javascript
console.log(statistical.settings)

// show in the console
// {
//     cache: {
//         enabled: true,
//         rootElementCount: 10,
//         subElementCount: 30
//     }
// }
```

* `enabled`: Active cache for the future calculation.
* `rootElementCount`: How many methods will be saved in the cache.
* `subElementCount`: How many results will be saved in rootElement (method saved).

To override the default settings, see below :

```javascript
statistical.settings = {
    cache: {
        enabled: true,
        rootElementCount: 100,
        subElementCount: 300
    }
};
```