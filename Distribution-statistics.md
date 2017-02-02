### Example

#### Binomial

`statistical.distribution.binomial(trials: Array, probability: number)`

```javascript
const binomial = statistical.distribution.binomial(10, 0.5);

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

`statistical.distribution.bernoulli(p: number)`

```javascript
const bernoulli = statistical.distribution.bernoulli(10, 0.5);

console.log(bernoulli);

// Show in the console :
// { 
//     '0': 0.5,
//     '1': 0.5, 
// }

```

#### Poisson

`statistical.distribution.poisson(lamba: number)`

```javascript
const poisson = statistical.distribution.poisson(0.85);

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

`statistical.distribution.chiSquaredGoodnessOfFit(dataSet: Array, distributionType: Function, significance: number)`

```javascript
const dataSet = [1, 2, 3, 4, 19, 5, 6, 6, 15, 50, 23, 14, 45];
const distributionType = statistical.distribution.poisson;
const chiSquaredGoodnessOfFit = statistical.distribution.chiSquaredGoodnessOfFit(dataSet, distributionType, 0.005);

console.log(chiSquaredGoodnessOfFit);

// Show in the console :
// false

```