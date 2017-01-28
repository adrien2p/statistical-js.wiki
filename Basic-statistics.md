## import library

```javascript
const statistical = require('statistical');
```

### Example

#### Sum

`statistical.sum(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const sums = statistical.sum(dataSet);

console.log(sums);

// Show in the console :
// 10
```

#### Median

`statistical.median(dataSet: Array)`

```javascript
const odddataSet = [0, 1, 2, 3, 4];
const evendataSet = [1, 2, 3, 4];

const median1 = statistical.sum(evendataSet);
const median2 = statistical.sum(odddataSet);

console.log(median1);
console.log(median2);

// Show in the console :
// 2
// 2.5
```

#### Mode

`statistical.mode(dataSet: Array)`

```javascript
const dataSet1 = [0, 1, 2, 3, 4];
const dataSet2 = [0, 1, 1, 2];

const mode1 = statistical.sum(dataSet);
const mode2 = statistical.sum(dataSet);

console.log(mode1);
console.log(mode2);

// Show in the console :
// [0, 1, 2, 3, 4]
// 1
```

#### Average

`statistical.average(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const avg = statistical.avg(dataSet);

console.log(avg);

// Show in the console :
// 2
```

#### Variance

`statistical.variance(dataSet: Array)`

```javascript
const dataSet = [0, 1, 2, 3, 4];
const variances = statistical.variance(dataSet);
console.log(variances);

// Show in the console :
// 2
```

#### Standard déviation

`statistical.stdDeviation(dataSet: Array)`

```javascript
const dataSet = [1, 2, 3];
const std = statistical.stdDeviation(dataSet);
console.log(std);

// Show in the console :
// 0.81...
```

#### Quartile

`statistical.quartile(dataSet: Array, index?: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const allQuartile = statistical.quartile(dataSet);
console.log(allQuartile);

const specificQuartile = statistical.quartile(dataSet, 2);
console.log(specificQuartile);

// Show in the console :
// [3, 6, 19, 50]
// 6
```

#### Percentile

`statistical. Percentile(dataSet: Array, index?: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const percentile = statistical.percentile(dataSet, 30);
console.log(percentile);

// Show in the console :
// 5
```