### Example

#### Min

`statistical.base.min(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const min = statistical.base.min(dataSet);

console.log(min);

// Show in the console :
// 0
```

#### Max

`statistical.base.max(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const max = statistical.base. max(dataSet);

console.log(max);

// Show in the console :
// 4
```

#### Sum

`statistical.base.sum(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const sums = statistical.base.sum(dataSet);

console.log(sums);

// Show in the console :
// 10
```

#### Median

`statistical.base.median(dataSet: Array)`

```javascript
const odddataSet = [0, 1, 2, 3, 4];
const evendataSet = [1, 2, 3, 4];

const median1 = statistical.base.median(evendataSet);
const median2 = statistical.base.median(odddataSet);

console.log(median1);
console.log(median2);

// Show in the console :
// 2
// 2.5
```

#### Mode

`statistical.base.mode(dataSet: Array)`

```javascript
const dataSet1 = [0, 1, 2, 3, 4];
const dataSet2 = [0, 1, 1, 2];

const mode1 = statistical.base.mode(dataSet1);
const mode2 = statistical.base.mode(dataSet2);

console.log(mode1);
console.log(mode2);

// Show in the console :
// [0, 1, 2, 3, 4]
// 1
```

#### Mean

`statistical.base.mean(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const mean = statistical.base.mean(dataSet);

console.log(mean);

// Show in the console :
// 2
```

#### Variance

`statistical.base.variance(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const variances = statistical.base.variance(dataSet);
console.log(variances);

// Show in the console :
// 2
```

#### Standard déviation

`statistical.base.stdDeviation(dataSet: Array)`

```javascript
const dataSet = [1, 2, 3];
const std = statistical.base.stdDeviation(dataSet);
console.log(std);

// Show in the console :
// 0.81...
```

#### Quartile

`statistical.base.quartile(dataSet: Array, index?: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const allQuartile = statistical.base.quartile(dataSet);
console.log(allQuartile);

const specificQuartile = statistical.base.quartile(dataSet, 2);
console.log(specificQuartile);

// Show in the console :
// [3, 6, 19, 50]
// 6
```

#### Summary

`statistical.base.summary(dataSet: Array)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];

const summary = statistical.base.summary(dataSet);
console.log(summary);

// Show in the console :
// {
//     min: 1,
//     max: 50,
//     sum: 193,
//     median, 6,
//     mode, 6,
//     mean: 14.84,
//     variance: 238.28,
//     stdDeviation: 15.43,
//     quantile:  [4, 6, 19, 50]
// }
```

#### Percentile

`statistical.base.percentile(dataSet: Array, index?: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const percentile = statistical.base.percentile(dataSet, 30);
console.log(percentile);

// Show in the console :
// 5
```

#### Factorial

`statistical.base.factorial(dataSet: Array)`

```javascript
const dataSet = [1, 2, 3, 4, 5];

const fac = statistical.base.factorial(dataSet);
console.log(fac);

// Show in the console :
// 120
```