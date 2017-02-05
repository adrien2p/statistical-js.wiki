### Exemple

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