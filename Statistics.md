### Example

#### Min

`statistical.methods.min(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const min = statistical.methods.min(sample);

console.log(min);

// Show in the console :
// 0
```

#### Max

`statistical.methods.max(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const max = statistical.methods. max(sample);

console.log(max);

// Show in the console :
// 4
```

#### Sum

`statistical.methods.sum(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const sums = statistical.methods.sum(sample);

console.log(sums);

// Show in the console :
// 10
```

#### Median

`statistical.methods.median(sample: Array)`

```javascript
const oddsample = [0, 1, 2, 3, 4];
const evensample = [1, 2, 3, 4];

const median1 = statistical.methods.median(evensample);
const median2 = statistical.methods.median(oddsample);

console.log(median1);
console.log(median2);

// Show in the console :
// 2
// 2.5
```

#### Mode

`statistical.methods.mode(sample: Array)`

```javascript
const sample1 = [0, 1, 2, 3, 4];
const sample2 = [0, 1, 1, 2];

const mode1 = statistical.methods.mode(sample1);
const mode2 = statistical.methods.mode(sample2);

console.log(mode1);
console.log(mode2);

// Show in the console :
// [0, 1, 2, 3, 4]
// 1
```

#### Mean

`statistical.methods.mean(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const mean = statistical.methods.mean(sample);

console.log(mean);

// Show in the console :
// 2
```

#### Variance

`statistical.methods.variance(sample: Array)`

```javascript
const sample = [0, 1, 2, 3, 4];
const variances = statistical.methods.variance(sample);
console.log(variances);

// Show in the console :
// 2
```

#### Standard déviation

`statistical.methods.stdDeviation(sample: Array)`

```javascript
const sample = [1, 2, 3];
const std = statistical.methods.stdDeviation(sample);
console.log(std);

// Show in the console :
// 0.81...
```

#### Quartile

`statistical.methods.quartile(sample: Array, index?: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const allQuartile = statistical.methods.quartile(sample);
console.log(allQuartile);

const specificQuartile = statistical.methods.quartile(sample, 2);
console.log(specificQuartile);

// Show in the console :
// [3, 6, 19, 50]
// 6
```

#### Summary

`statistical.methods.summary(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];

const summary = statistical.methods.summary(sample);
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

`statistical.methods.percentile(sample: Array, index?: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 15, 50, 23, 14, 45];

const percentile = statistical.methods.percentile(sample, 30);
console.log(percentile);

// Show in the console :
// 5
```

#### Harmonic mean
`statistical.methods.harmonicMean(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const hm = statistical.methods.harmonicMean(sample);
console.log(hm);

// Show in the console :
// 1.92...
```

#### Geometric mean
`statistical.methods.geometricMean(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const gm = statistical.methods.geometricMean(sample);
console.log(gm);

// Show in the console :
// 2.21...
```

#### InterQuartile Range
`statistical.methods.interQuartileRange(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];

const iq = statistical.methods.sampleVariance(sample);
console.log(iq);

// Show in the console :
// 15
```

#### Non biased variance
`statistical.methods.sampleVariance(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const sv = statistical.methods.sampleVariance(sample);
console.log(sv);

// Show in the console :
// 1.66...
```

#### Non biased Standard deviation
`statistical.methods.sampleStdDeviation(sample: Array)`

```javascript
const sample = [1, 2, 3, 4];

const sstd = statistical.methods.sampleStdDeviation(sample);
console.log(sstd);

// Show in the console :
// 1.29...
```

#### Covariance
`statistical.methods.covariance(sample1: Array, sample2: Array)`

```javascript
const sample1 = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 
const sample2 = [1, 2, 30, 10, 19, 50, 6, 2, 15, 5, 3, 4, 
const cov = statistical.methods.covariance(sample1, sample2);

console.log(cov);

// Show in the console :
// -53.13
```

#### Factorial

`statistical.methods.factorial(sample: Array)`

```javascript
const sample = [1, 2, 3, 4, 5];

const fac = statistical.methods.factorial(sample);
console.log(fac);

// Show in the console :
// 120
```

#### Binomial

`statistical.methods.binomial(trials: Array, probability: number)`

```javascript
const binomial = statistical.methods.binomial(10, 0.5);

console.log(binomial);

// Show in the console :
// { 
//     '0': 0.0009765625,
//     '1': 0.009765625,
//     '2': 0.0439453125,
//     '3': 0.1171875,
//     '4': 0.205078125,
//     '5': 0.24609375,
//     '6': 0.205078125,
//     '7': 0.1171875,
//     '8': 0.0439453125,
//     '9': 0.009765625,
//     '10': 0.0009765625 
// }

```

#### Bernoulli

`statistical.methods.bernoulli(p: number)`

```javascript
const bernoulli = statistical.methods.bernoulli(0.5);

console.log(bernoulli);

// Show in the console :
// { 
//     '0': 0.5,
//     '1': 0.5, 
// }

```

#### Poisson

`statistical.methods.poisson(lamba: number)`

```javascript
const poisson = statistical.methods.poisson(0.85);

console.log(poisson);

// Show in the console :
// { 
//     '0': 0.4274149319487267,
//     '1': 0.3633026921564177,
//     '2': 0.1544036441664775,
//     '3': 0.043747699180501955,
//     '4': 0.009296386075856667,
//     '5': 0.001580385632895633,
//     '6': 0.00022388796466021467
// }

```

#### Chi Squared Goodness of Fit

`statistical.methods.chiSquaredGoodnessOfFit(sample: Array, distributionType: Function, significance: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const distributionType = statistical.methods.poisson;
const chiSquaredGoodnessOfFit = statistical.methods.chiSquaredGoodnessOfFit(sample, distributionType, 0.005);

console.log(chiSquaredGoodnessOfFit);

// Show in the console :
// false

```

#### T-test on one sample
`statistical.methods.tTestOneSample(sample: Array, mu: number)`

```javascript
const sample = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const ttest = statistical.methods.tTestOneSample(sample, 15);

console.log(ttest);

// Show in the console :
// -0.03...

```

#### T-test on two sample

`statistical.methods.tTestOneSample(sample1: Array, sample2: Array)`

```javascript
const sample1 = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const sample2 = [2, 3, 4, 5, 20, 6, 7, 7, 15, 50, 23, 14, 45];
const ttest = statistical.methods.tTestOneSample(sample1, sample2);

console.log(ttest);

// Show in the console :
// -0.52...

```

#### Perceptron (Single-layer)

`statistical.ml.Perceptron();`

```javascript
const perceptron = new statistical.ml.Perceptron({
    learningRate: 0.4,
    bias: 0.5
});

for (let i = 0; i < 10; i++) {
    perceptron.train({ in: [1, 1], out: 1 });
    perceptron.train({ in: [0, 1], out: 0 });
    perceptron.train({ in: [1, 0], out: 0 });
    perceptron.train({ in: [0, 0], out: 0 });
}
    
const res = perceptron.predict([0.2, 1]);
console.log(res);

// Show in the console :
// 0
```