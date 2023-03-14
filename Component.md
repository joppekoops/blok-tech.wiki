# Client-Side Component
My component for frontend is a form to post an advertisement on my side. There are also a couple other pages, just to make the concept work, but they are not necessarily progressive enhanced.

## The different steps
As I mentioned in [Interface](https://github.com/joppekoops/blok-tech/wiki/Interface), I wanted my form to have 5 different steps. I did this with JavaScript, but I made sure the form was still usable without it.

With JavaScript there are buttons to navigate to the next and previous step, and without JavaScript these buttons are hidden with `display: none;` in the CSS and the form elements are just below each other. I did have to do some styling in the JavaScript to make them visible again:
```js
prevButton.style.display = 'flex'
nextButton.style.display = 'flex'
submitButton.style.display = 'none'
```
But I think this is okay, because it makes the enhancement possible.

|![Form with JavaScript](./assets/form-with-js.png)|![Form without JavaScript](./assets/form-without-js.png)|
|---|---|
|Form with JavaScript|Form without JavaScript|

To navigate to any step I created the following function.

```js
 const goToStep = (step) => {
	steps.forEach((step) => {
		step.style.display = 'none'
	})

	steps[step - 1].style.display = 'block'

	switch (step) {
		case 1:
			prevButton.style.display = 'none'
			nextButton.style.display = 'flex'
			submitButton.style.display = 'none'
			break

		case 5:
			prevButton.style.display = 'flex'
			nextButton.style.display = 'none'
			submitButton.style.display = 'flex'
			break

		default:
			prevButton.style.display = 'flex'
			nextButton.style.display = 'flex'
			submitButton.style.display = 'none'
			break
	}

	currentStep = step
}
```

While this is a simple function that can take you to any page, it is used within more extensive functions that check all the fields of the current step. Before using the `goToStep()` function to go to the next step.

An example:

```js
case 1:
	if(emptyInput(titleInput)) {
		setInvalid(titleInput, 'Je moet een titel invullen!')
		break
	}

	if(inputIsNotText(titleInput).value) {
		setInvalid(titleInput, `${inputIsNotText(titleInput).reason} is niet toegestaan.`)
		break
	}

	setValid(titleInput)
	goToStep(2)

	break
```

As you can see, I use other function, that I can reuse, to minimize the amount of duplicate code.
  
## The image input
For the image input, I wanted to display the images when the user inputs them. I did this with JavaScript and the file API. This does not work when JavaScript gets disabled, but because it is just an HTML file input, it is still possible to upload files.

You can read about how I did this in [API's Research](https://github.com/joppekoops/blok-tech/wiki/Api)

|![File upload with JavaScript](./assets/file-input-with-js.png)|![File upload without JavaScript](./assets/file-input-without-js.png)|
|---|---|
|File upload with JavaScript|File upload without JavaScript|


## Submitting the form
Because the user has to input a lot of data, I wanted to submit the form without reloading the page. This way, if something goes wrong, the user does not have to enter all the data a second time. This is done by using the fetch API.

Without JavaScript, the form submits like normal, so in the JavaScript I first have to prevent the default.

```js
const submitForm = (event) => {
	event.preventDefault()
```

I can then add all the form elements to a FormData object like this:

```js
let formData = new FormData()

	//Set form data

	formData.append('title', titleInput.value)
```

This also makes it possible to submit my image array:

```js
images.forEach(image => {
	formData.append('images', image)
})
```

And finally, I can submit using fetch:

```js
fetch(endPoint, {
	method: 'POST',
	headers: {
		Accept: 'application/json'
	},
	body: formData
}).then(response => response.json()).then(data => {
	if(data.success) {
		submitButton.classList.remove('loading')
	}
})
```

While this is happening, I also add a spinner to the submit button, that I made with CSS.

```js
submitButton.classList.add('loading');
```

```css
form-navigation button.loading:after {
	content: '';
	display: inline-block;
	height: 1em;
	aspect-ratio: 1/1;
	border-radius: 50%;
	border-style: solid;
	border-color: white transparent;
	border-width: 3px;
	animation: rotate 2s linear infinite;
}

@keyframes rotate {
	from {
		rotate: 0deg;
	}

	to {
		rotate: 360deg;
	}
}
```

## Positioning the buttons above the mobile keyboard
Normally the form control buttons would be hidden behind the mobile keyboard, but I wanted them to be on top. I first did this by using some JavaScript:

```js
window.visualViewport.addEventListener('resize', () => {
	controls.style.top = window.visualViewport.height - controls.height + 'px'
})
```

But later I found it could also be done with CSS in [this article](https://www.bram.us/2021/09/13/prevent-items-from-being-hidden-underneath-the-virtual-keyboard-by-means-of-the-virtualkeyboard-api/). I was happy this was also possible because this makes it progressively enhanced.

```css
margin-bottom: env(keyboard-inset-height);
```

<img src="./assets/buttons-above-keyboard.jpg" width="300">

## With only HTML
When the JavaScript and CSS are both disabled, my form is just a normal HTML form, because I used input elements.

|![Form with only HTML](./assets/form-only-html.png)|![Form with only HTML](./assets/form-only-html2.png)|
|---|---|

The labels are even in the correct place, because I used a `<div class='input'></div>` around each element. Although this was not for this purpose in the first place, I think it is a good solution.

## Browser Support
With browser support, it is also kind of progressively enhanced. Firefox gives the best experience, and Chrome does not place the form control buttons above the mobile keyboard. But that is the only problem I could find, so I am very happy with this.

## Sources
- gskinner. (n.d.) email address validation. regexr https://regexr.com/3e48o

- Maycow Moura (2014, November 13) Concrete JavaScript regular expression for accented characters (diacritics). Stack Overflow. https://stackoverflow.com/a/26900132

