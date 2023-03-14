# Database Structure
Before I started with 'blok tech' I used and *mySQL* database to make my own website. This made me a bit sceptical about *noSQL* databases, because the data is not structured by default. While *mySQL* places the data in a table and kind of forces you to structure it, *MongoDB* just stores whatever you give it.

This did make it easy to input data for the first time. I did not have to set up a table etc. But you need to be careful when getting the data back, because it could be in a different structure than you want. I find that it is really easy to make a mess in *MongoDB*.

Eventually I came up with a structure for storing my advertisements. It is still not checking if all the data is in the correct format, but at least it wont insert it when it is not correct.

## The structure
![document in database](./assets/database.png)

For each advertisement, a document is inserted in the advertisements collection, just like the one in the image above.
All the documents have the same keys with the form values attached to them in *Nodejs*. 

```node
collection.insertOne({
	time: new Date(), //To sort the advertisements
	title: req.body.title,
	description: req.body.description,
	images: images,
	location: req.body.location,
	locationType: req.body.location_type,
	locationSize: req.body.location_size,
	services: {
		parkingPlaces: req.body.parking_places,
		electricity: checkboxToBool(req.body.electricity),
		threePhaseElectricity: checkboxToBool(req.body.three_phase_electricity),
		water: checkboxToBool(req.body.water)
	},
	contactInformation: {
		fullName: req.body.name,
		email: req.body.email,
		phone: `+31 ${req.body.phone}`
	}
})
```

This way when I get the data back I always get the same usable format.

## Sources
- PedroTech (2021) Uploading Images with Multer | NodeJS and ExpressJS [video]. YouTube. https://www.youtube.com/watch?v=wIOpe8S2Mk8 