# Performance

To provide you the possibility to extract immediately the performance of the execution of statistic on you dataSet, i've made a method `statistical.performance(methodName: string, param: Array): param of the method to execute it`

### Example

If you have a dataSet with 1 millions data, and you want to know the execution time of a stdDeviation you can do it like that :

```javascript
const dataSet = Array.from({length: 1000000}, (v, k) => Math.floor(Math.random() * 1000));
const res = statistical.performance('stdDeviation', dataSet);

console.log(res)

// Show in the console :
// ~~330ms
```