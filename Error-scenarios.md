# Introduction
This project is based on user that uses sensitive information. Because we are searching up medicine and adding to the correct data from API, buggy-ness can give the user a bad experience with the application. Therefore bugs and errors are not desirable. 

## Which errors are we handling?

To find out what to repair before we know what is broken, we had to break the app a lot.
* Normal picture without text
* Pictures with quotes
* Normal medicine data

Soon we found out that tesseract will try and search for text in pictures and eventually stops searching if nothing is found. On pictures we saw that, it still had a length of 4 or less which indicates only the information about the picture. These are the original name, which image type and some more. So easy fix would be:

```js
if(text.length <= 4) do stuff
```

But we need data so a better way to hook this up is connecting it with data that is or hasn't been fetched.

```js
 if (!meds[0] || !meds[0].id) do more stuff
```

We are constantly looking for a way to get data fast and true to searched. So after scanning the text, we wanted data. Here we choose to clean it up before sending it to the client. 
The scanned text has go through some verification to move to the next step:
1. RVG recognition
1. Text comparison rating

First RVG, this is important because the medicine box often has a registration number. This way we can get data faster and don't need to go search in all of the text.
With `Regex` we can find the specific string with the rest of the registration.
```js
 const regex = /(rvg \d+(\.\d)*)|(eu \d+(\.\d)*)| (rvh \d+(\.\d)*)/gi
```

Second text rating, here we use npm `string-simmilarity` to compare two string with each other. The packages gives us the closest or even the `bestMatch`.

Full code:
```js
    if (medicine.rating >= 0.4) {
        const medicineData = medicines.filter(meds => {
            return meds.name == medicine.target
        })
        return medicineData
    }
    if (rvgResults) {
        const rvgData = medicines.filter(meds => meds.registrationNumber.includes(rvgResults[1]))
        return rvgData
    }
```

## Try and Catch?

Somehow some error handling was not doing what it's supposed to do. I came across this problem when an element is not existing yet. At some point it will bug the crap out of the error handling giving us an error 

`
UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch().
`

Here I learned that `if statements` where not enough. So I tried and catch the if statements.
```js
 try {
            // add new medicine id to history
            if (!req.session.medicineScans) {
                req.session.medicineScans = []
                req.session.medicineScans.push(meds[0].id)
                res.render('pages/scan', {
                    text: text,
                    meds: meds[0],
                    image: req.file.filename
                })
            } else {
                req.session.medicineScans.push(meds[0].id)
                res.render('pages/scan', {
                    text: text,
                    meds: meds[0],
                    image: req.file.filename
                })
            }
        } catch {
            console.log(meds)
            if (!meds[0] || !meds[0].id) {
                res.render('pages/scan', {
                    text: text,
                    image: req.file.filename
                })
            }
        }
```
A little workaround, it's actually the same code but instead of else as final it's inside a catch. This somehow works with super magical reason I cannot explain. It's probably a secret. The endpoint is a no buggy error handling and it actually catches the error well.

## Conclusion
This a short way of showing the thought during the project. Error handling is hard concept because, you don't want to break your app. But it is worse when it breaks when looking up some medicine. Thinking about how to safely use the app and what to do when things break is a fun experiment and can result in better user flow and gives more meaning of the application.