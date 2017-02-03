### Example

#### Chi Squared Goodness of Fit

`statistical.test.chiSquaredGoodnessOfFit(dataSet: Array, distributionType: Function, significance: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const distributionType = statistical.distribution.poisson;
const chiSquaredGoodnessOfFit = statistical.distribution.chiSquaredGoodnessOfFit(dataSet, distributionType, 0.005);

console.log(chiSquaredGoodnessOfFit);

// Show in the console :
// false

```