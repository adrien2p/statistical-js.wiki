### Example

#### Chi Squared Goodness of Fit

`statistical.chiSquaredGoodnessOfFit(sample: Array, distributionType: Function, significance: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const distributionType = statistical.poisson;
const chiSquaredGoodnessOfFit = statistical.chiSquaredGoodnessOfFit(sample, distributionType, 0.005);

console.log(chiSquaredGoodnessOfFit);

// Show in the console :
// false

```

### T-test on one sample
`statistical.tTestOneSample(sample: Array, mu: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const ttest = statistical.tTestOneSample(sample, 15);

console.log(ttest);

// Show in the console :
// -0.03...

```

### T-test on two sample

`statistical.tTestOneSample(sample1: Array, sample2: Array)`

```javascript
const sample1 = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const sample2 = [2, 3, 4, 5, 20, 6, 7, 7, 15, 50, 23, 14, 45];
const ttest = statistical.tTestOneSample(sample1, sample2);

console.log(ttest);

// Show in the console :
// -0.52...

```