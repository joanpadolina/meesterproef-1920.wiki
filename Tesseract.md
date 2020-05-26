# Introduction

Because this project was aimed for a new concept, Machine Learning, I looked around what I could use to scan you tekst from an image. After a while I look more into the [Tesseract](https://github.com/tesseract-ocr) which main goal was to use Optical Character Recognition (OCR). This was the perfect library to create the scanner app.

## Installation

At first it looked _hella_ scary to begin such library but because of their documentation it was pretty easy to use at the end. There are few you can use and this van be very confusing.

__Tesseract.js__ 
First I've installed this in my npm which would work at no time by adding this code you your appliction.

```js
const { createWorker } = require('tesseract.js')

const worker = createWorker({
    logger: m => console.log(m),
})

async function imageToText(image) {
    await worker.load()
    await worker.loadLanguage('nld')
    await worker.initialize('nld')
    const {
        data: {
            text
        }
    } = await worker.recognize(image)
    await worker.terminate()
    return text
}
```

In short: You create a new worker for the tesseract to work on and this is the basic setup from the documentation. But later we found out that this loaded way slower than anticipated. At first you I though it was part of the progress because it's not easy to render text from an image. 
The worker is constantly looking and awaiting to even begin the process of decoding text. 

## So faster is what we need..

Next try with `node-tesseract-ocr`.
A little bit complexer than the Tesseract.js, here we have to brew install tesseract itself by going `brew install tesseract`. 
And the initializer of the tesseract is much smaller and more understandable;

```js
const tesseract = require('node-tesseract-ocr');

async function imageToText(image) {
	const config = {
		lang: "eng",
		oem: 1,
		psm: 3,
	}

	return tesseract.recognize(image, config)
		.then(text => text)
		.catch(error => {
			console.log(error.message)
		})
}
```

* `oem` // Specify OCR Engine mode. 1 = Neural nets LSTM only
* `psm` // Set Tesseract to only run a subset of layout analysis and assume a certain form of image. 3 = Fully automatic page segmentation, but no OSD. (Default)
And both of code needs to `recognize` the tessearct, so at the end they're almost the same but the node version is alot quicker to render.


## Source

* [Tesseract oem psm](https://github.com/tesseract-ocr/tesseract/blob/master/doc/tesseract.1.asc)