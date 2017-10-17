There are two main types of objects in the frontend of a Tapestry page: Hyperimages, and Hyperactions. 

*Hyperimages* are the interactive `<img>` tags that show a rendered dataset. 

*Hyperactions* are special `<a>` tags that enable an alternative way of interacting with hyperimages. 

### Hyperimages
A hyperimage usually looks like so:

`<img class="hyperimage" data-dataset="some server-side configuration name">`

For timeseries datasets, hyperimages also support the timesteps that they will be rendering (representing). A hyperimage tag with the timerange attribute would look like below:

`<img class="hyperimage" data-dataset="some server-side configuration name" data-timerange="5..10">` 


