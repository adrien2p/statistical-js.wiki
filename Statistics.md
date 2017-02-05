### Example

#### Min

`statistical.min(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const min = statistical.min(sample);

console.log(min);

// Show in the console :
// 0
```

#### Max

`statistical.max(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const max = statistical. max(sample);

console.log(max);

// Show in the console :
// 4
```

#### Sum

`statistical.sum(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const sums = statistical.sum(sample);

console.log(sums);

// Show in the console :
// 10
```

#### Median

`statistical.median(sample: Array)`

```javascript
const oddsample = [0, 1, 2, 3, 4];
const evensample = [1, 2, 3, 4];

const median1 = statistical.median(evensample);
const median2 = statistical.median(oddsample);

console.log(median1);
console.log(median2);

// Show in the console :
// 2
// 2.5
```

#### Mode

`statistical.mode(sample: Array)`

```javascript
const sample1 = [0, 1, 2, 3, 4];
const sample2 = [0, 1, 1, 2];

const mode1 = statistical.mode(sample1);
const mode2 = statistical.mode(sample2);

console.log(mode1);
console.log(mode2);

// Show in the console :
// [0, 1, 2, 3, 4]
// 1
```

#### Mean

`statistical.mean(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const mean = statistical.mean(sample);

console.log(mean);

// Show in the console :
// 2
```

#### Variance

`statistical.variance(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const variances = statistical.variance(sample);
console.log(variances);

// Show in the console :
// 2
```

#### Standard déviation

`statistical.stdDeviation(sample: Array)`

```javascript
const sample = [1, 2, 3];
const std = statistical.stdDeviation(sample);
console.log(std);

// Show in the console :
// 0.81...
```

#### Quartile

`statistical.quartile(sample: Array, index?: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const allQuartile = statistical.quartile(sample);
console.log(allQuartile);

const specificQuartile = statistical.quartile(sample, 2);
console.log(specificQuartile);

// Show in the console :
// [3, 6, 19, 50]
// 6
```

#### Summary

`statistical.summary(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];

const summary = statistical.summary(sample);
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

`statistical.percentile(sample: Array, index?: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const percentile = statistical.percentile(sample, 30);
console.log(percentile);

// Show in the console :
// 5
```

#### Harmonic mean
`statistical.harmonicMean(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const hm = statistical.harmonicMean(sample);
console.log(hm);

// Show in the console :
// 1.92...
```

#### Geometric mean
`statistical.geometricMean(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const gm = statistical.geometricMean(sample);
console.log(gm);

// Show in the console :
// 2.21...
```

#### InterQuartile Range
`statistical.interQuartileRange(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];

const iq = statistical.sampleVariance(sample);
console.log(iq);

// Show in the console :
// 15
```

#### Non biased variance
`statistical.sampleVariance(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const sv = statistical.sampleVariance(sample);
console.log(sv);

// Show in the console :
// 1.66...
```

#### Non biased Standard deviation
`statistical.sampleStdDeviation(sample: Array)`

```javascript
const sample = [1, 2, 3, 4];

const sstd = statistical.sampleStdDeviation(sample);
console.log(sstd);

// Show in the console :
// 1.29...
```

#### Covariance
`statistical.covariance(sample1: Array, sample2: Array)`

```javascript
const sample1 = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 
const sample2 = [1, 2, 30, 10, 19, 50, 6, 2, 15, 5, 3, 4, 
const cov = statistical.covariance(sample1, sample2);

console.log(cov);

// Show in the console :
// -53.13
```