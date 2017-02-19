To provide you with the best performance when using `statistical-js`, this library has implemented a variable cache system to save the last calculations.

This cache is configurable to choose how many methods and calculations can be saved.

Careful, the cache is not available for machine learning !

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
 
> Permits the activation of the cache.

* `rootElementCount`: How many methods will be saved in the cache.  

> Manage the number of called methods saved in the cache.

* `subElementCount`: How many results will be saved in rootElement.  

> Manage the number of results `{date: Date, dataSet: Array, result: any}` saved in the method cache.

If you need to override the default settings :

```javascript
statistical.settings = {
    cache: {
        enabled: true,
        rootElementCount: 100,
        subElementCount: 300
    }
};
```