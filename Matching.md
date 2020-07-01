# Introduction

The important thing in this app is matching result with the API.
To give the best match for the user some thing are used like `stringsimilarity` and a few `if statements`.

## Just by string

String-similarity uses it's own code all you need to find matches in two strings.
So because the api are objects we need to `map` to the right string.

```js
const medicineNames = medicines.map(medicine => medicine.name)
const medicine = stringSimilarity.findBestMatch(value, medicineNames).bestMatch
```
Well that was easy! But now you get everything which matches the best and also the one with 0 ratings. Because it always want to give you a result. This needs to be solve..

```js
 if (medicine.rating >= 0.4) {
        const medicineData = medicines.filter(meds => {
            return meds.name == medicine.target
        })
        return medicineData
    }

```

Asking __only__ for results with rating above 0.4 gives a more accurate results.

## Sometimes it just gives the wrong results

The string is not always reliable. It sometimes give you the wrong results which gives the application a not so trustable  feeling.
`RVG` are sometimes labeled in the box. So let's try and find this before string similarity is activated.

```js
// the value is what comes out of the OCR
const rvgResults = regexComply(value) 

// a regex specially made for find the RVG, RVH and EU

function regexComply(stringResults) {
    const text = stringResults
    if (text) {
        const regex = /(rvg \d+(\.\d)*)|(eu \d+(\.\d)*)| (rvh \d+(\.\d)*)/gi
        const found = text.match(regex)
        return JSON.stringify(found).replace(/[\[\]"]+/g, "").split(' ')
    } else {
        console.log('nothing')
        return undefined
    }
}

// Find the right match in the api
if (rvgResults) {
    const rvgData = medicines.filter(meds => meds.registrationNumber.includes(rvgResults[1]))
    return rvgData
 }

```