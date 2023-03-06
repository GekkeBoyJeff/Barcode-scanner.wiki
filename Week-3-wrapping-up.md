# Wrapping up

## Adding support for loading multiple images
Since the api gives multiple images I wanted the user to find these images aswell.
I did this by defining an array with keys. Therse keys hold url's to the actual images.
The foreach loop through the array. for each key it checks if the url is not empty. and if so, it creates a new image element with the source corresponding to the actual data source.

```JS
async function renderImages(data) {
    // Get the image container element
    const imageContainer = document.querySelector("section:nth-of-type(3) figure div");
  
    // Define an array of the image URL keys
    const imageUrls = [
        "image_front_url",
        "image_ingredients_url",
        "image_nutrition_url",
        "image_url",
    ];
  
    imageUrls.forEach((url) => {
        if (url) { // Check if the URL is not empty
            console.log(data.product[url])
            console.log(url)
            const image = document.createElement("img"); // Create a new image element
            image.src = data.product[url]; // Set the image source to the corresponding URL
            imageContainer.appendChild(image); // Append the image to the container
        }
    });
}
```

## Error on loading multiple product images
The images on the product page did not disapear when the user makes a new search. I fixed this by making another function which checks if the container has a child in it.

```JS
async function checkForLoadedData() {
    while (imageContainer.firstChild) {
        imageContainer.innerHTML = '';
    }
}
```

if it has a child it clears the image container.