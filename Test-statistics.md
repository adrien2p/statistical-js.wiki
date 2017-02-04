### Example

#### Chi Squared Goodness of Fit

`statistical.chiSquaredGoodnessOfFit(dataSet: Array, distributionType: Function, significance: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const distributionType = statistical.poisson;
const chiSquaredGoodnessOfFit = statistical.chiSquaredGoodnessOfFit(dataSet, distributionType, 0.005);

console.log(chiSquaredGoodnessOfFit);

// Show in the console :
// false

```

### T-test on one sample
`statistical.tTestOneSample(dataSet: Array, mu: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const ttest = statistical.tTestOneSample(dataSet, 15);

console.log(ttest);

// Show in the console :
// -0.03...

```

### T-test on two sample

`statistical.tTestOneSample(dataSet1: Array, dataSet2: Array)`

```javascript
const dataSet1 = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const dataSet2 = [2, 3, 4, 5, 20, 6, 7, 7, 15, 50, 23, 14, 45];
const ttest = statistical.tTestOneSample(dataSet1, dataSet2);

console.log(ttest);

// Show in the console :
// -0.52...

```