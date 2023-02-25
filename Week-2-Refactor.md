# Refactor
The teachers directly started with telling us to refactor our code.
They will be talking about Routes en Modules

## Routes
```
This is just like server side programming.
```
_'Sophie van der Burg'_

### Hash router
We're going to try to change the state of the application by changing the hash of the url. 
The hash of the page is an ID to which you can navigate to.

```JS
window.addEventListener('hashchange', function(){
	console.log('hash has changed')
}, false);
```
- false disables javascript bubbling (it disables)
if the hash changed then do the following switch case

they showed an example with a switch case statement to change the content based on the hash in the URL
```JS
switch (hash){
	case '#Home':
		routerview.innerHTML('')
		break;
	case '#'
}
```


```
It is almost like we're building our own framework
```
_'Lotte Koblens'_

# Modules
The thing is that there are a lot of things going on in our code. We do everything in one single function instead of  seperating our functions so that we can do stuff with it.
We need to **Have structure** by making **ES Modules** 

## Es modules
Split code into seperate files and import them when needed.
- Only main script in HTML
- export / import bindings
- Modules always execute in strict mode
	- Script mode is like an angry teacher grading you. for example: you can't change a veriable before setting the variable.
- defer by default
- scoped by default.
	- **What is a scope?**
		- Where does a variable live?
		- you can't access variables from other modules.

They gave an example on how to import functions
```JS
import { getData } from './api.js'
import { render } from './render.js'
import { loader } from './loader.js'
import { updateUI } from './ui.js'
```

# Start with adding content to the app.
I wasn't far enough with my application to start implementing everything in the lesson of this week yet. So I continued with my application. For a start I wanted to set up a good structure for my HTML.

```HTML
    <main>
        <section> <!-- Home page -->
            <button>
                Profile
            </button>
            <button>
                Scan
            </button>
        </section>
        <section> <!-- Barcode scanner page -->
            <button>back</button>
            <h2>Scan a QR Code</h2>
            <p>Scan a QR code to see the result.</p>
            <video id="video" autoplay></video>
            <button>
                Start
            </button>
            <button>
                Stop
            </button>
            <label>
                <input type="search">
            </label>
            <input type="submit" value="">
        </section>
        <section> <!-- product page-->
            <div>
                <button>
                    Favorite <!-- Favorite button -->
                </button>
            </div>
            <button>back</button>
            <figure>
                <img src="" alt="">
                <figcaption>
                    <p>Broncode</p>
                    <p></p> <!-- ean number -->
                    <p></p> <!-- Category -->
                </figcaption>
            </figure>
            <h2>Result</h2>
        </section>
    </main>
```

Without any CSS it didn't really look that well yet but functionality needed to be added first.

Before making any big changes any further I wanted to make different modules of my code. this was easy to do luckily. Because I was able to put everything into modules, the code of my main javascript file looked really clean.

```JS
import { router } from './modules/router.js'
import { enableCamera } from './modules/enableCamera.js'
import { disableCamera } from './modules/disableCamera.js'

var startCamera = document.querySelector('section > button:first-of-type')
var stopCamera = document.querySelector('section > button:last-of-type')

startCamera.addEventListener('click', () => {
    enableCamera();
})

stopCamera.addEventListener('click', () => {
    disableCamera();
})

window.onload = router(); /* als de pagina laadt, voer dan de router functie uit */

window.addEventListener('hashchange', function () {
    router()
}, false);
```

The function below executes when the page is loaded. This calls the router function which is in a module that checks what the hash is of the page.
```JS 
window.onload = router();
``` 

```JS
/* router.js */

export function router() {
    switch (window.location.hash) {
        case '#home':
            console.log('home')
            break;
        case '#scan':
            console.log('scan')
            break;
        case '#product':
            console.log('product')
            break;
        default:
            console.log('default')
            break;
    }
}
```

With this, I could do different functions per page (or rather per case).

After this I decided to do some more styling. I started adding some css, however I am still not happy with the design. I added a color scheme which updates some variables.
![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/week2designPhase.png)
In the image above you can see the black theme with the ''bit' of styling. On mobile however you can see the difference even better.
On mobile however you can see the difference even better. I changed the layout and colors a bit. I also added the static bottom bar. 

Before             |  After
:-------------------------:|:-------------------------:
![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/w2D1Before.png)  | ![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/w2D1After.png) 

# More visual changes

## Black and white theme

home             |  scan
:-------------------------:|:-------------------------:
![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/homeDesignFinal.png) ![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/homeFinalDesignWhite.png) | ![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/scanDesignFinal.png)![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/searchFinalDesignWhite.png)

I added custom properties, support for black and white theme and a max-width for the content. 
```CSS
:root {
    --background-color: #020202;
    --darker-background-color: #0d0d16;
    --text-color: #f5f5f5;
    --solid-accent-color: rgb(85 5 118);
    --accent-color: linear-gradient(309deg, rgb(85 5 118) 0%, rgb(28 32 167) 100%);
    --darker-accent-color: #a068ff;
    --blurred-bg-color: rgb(47 47 47 / 45%);
}

@media (prefers-color-scheme: light) {
    :root {
        --background-color: #c7e7ff;
        --text-color: #313131;
        --header-color: #06365a;
        --solid-accent-color: rgb(97 136 165);
        --darker-background-color: white;
        --accent-color: linear-gradient(135deg, rgba(199, 231, 255, 1) 0%, rgba(82, 181, 255, 1) 100%);
        --blurred-bg-color: rgb(179 222 255 / 77%);
    }

    button {
        color: var(--header-color);
    }

    button:hover {
        filter: hue-rotate(-25deg);
    }

    section:nth-of-type(2) button:nth-of-type(n+2) {
        color: var(--header-color);
    }

    header {
        background: var(--background-color);
    }
}
```

## Focus slider
While setting up the theme I noticed that my camera at home sucks. it keeps losing focus. Because this might be a problem for others I thought I could implement a custom slider which changes the focus.

```JS
// https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getSettings
// https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getCapabilities
// Get camera track and capabilities
            const track = stream.getVideoTracks()[0];
            const capabilities = track.getCapabilities();

            // Check if focus distance is supported or not
            if (!capabilities.focusMode) {
                return;
            }
  
            // Check if focus distance setting is supported or not
            // https://developer.mozilla.org/en-US/docs/Web/API/MediaTrackCapabilities/focusDistance
            const input = document.querySelector('input[type="range"]');
            input.min = capabilities.focusDistance.min;
            input.max = capabilities.focusDistance.max;
            input.step = capabilities.focusDistance.step;
            input.value = track.getSettings().focusDistance;
  
            // Add event listener to update focus distance
            if (!input.classList.contains('hidden')) {
                input.oninput = function (event) {
                    // https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/applyConstraints
                    track.applyConstraints({
                        advanced: [{
                            focusMode: 'manual',
                            focusDistance: event.target.value
                        }]
                    });
                };
            }
```
So based on what the minimum and maximum focusdistance is, I set the min and max of the range slider. I constantly update the focusDistance when there is an input change for that slider.

This works but not on every browser and device. 

## loading state
After this I wanted to make a loading state for the video since it can take a while for the video to load.

I did this by setting a variable named isLoading to true at the start.
I placed the rest in a try catch statement. The try catch statement also has a finally state which will run after one of these has run.

```JS
let isLoading = true;

document.querySelector('section:nth-of-type(2) div video').classList.add('skeleton')

/* ... code ... */

	try{
	/* getting and setting the video stream & media devices here... */
	/* Also adding the slider from above */
	}
	catch(error){
		console.log(error)
	}
	finally {
		// Set loading flag to false
		isLoading = false;
	}
}
    if (!isLoading) {
        document.querySelector('section:nth-of-type(2) div video').classList.remove('skeleton')
        console.log('stop loading')
    }
```

Which looks like this:
![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/scanPageLoadingState.png)
It is an animation which is put on the div on top of the video element and on the video element itself
```CSS
.skeleton {
    opacity: .7;
    animation: skeleton-loading 1s linear infinite alternate;
} 

section:nth-of-type(2) div:has(> .skeleton)::after {
    content: 'Loading...';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3em;
    filter: opacity(0.7);
}
  
@keyframes skeleton-loading {
    0% {
        background: hsl(200, 20%, 70%)
    }
    100% {
        background: hsl(200, 20%, 95%)
    }
}
```

# Refactor and Design
Planning:
- activity diagram

### Activity diagram

```
When I was working at Blizzard I was making UI flow diagrams and I noticed that a few engineers were hanging the documents on their walls for reference
``` 
_'Stone librande'_

## Stappenplan
1. Sketch all states of your SPA and create a WireFlow
2. Add a swimlane with url/hash for the different states
3. Add a swimlane for the Control Flow, use psuedo code for all modules and methods
4. Add your Activity Diagram to the readme
5. Code.. code... code...

0 Empty state -> 1 Loading state -> 

## Debugging
The application does not work on various devices. In fact, it only seems to work on Android phones and some Windows devices.
Now after hours of debugging I found out that the 'BarcodeDetector' is not supported by many browsers. [Click on this link for more information](https://developer.mozilla.org/en-US/docs/Web/API/BarcodeDetector#browser_compatibility)

![](https://github.com/GekkeBoyJeff/Barcode-scanner/blob/main/assets/barcodeDetectorCompatibility.png)

# Feedback week 2

## Unnecessary eventListeners

I had a lot of feedback this week. Instead of using buttons and giving them an eventListener I was told to use an a tag instead. I did not want to agree with it though. Since this is a one-page application and I only simulate new 'pages' by hiding sections I thought buttons would semanticly be better. 
However, I do agree that it looks horrible in the javascript file.

```JS
document.querySelector('section:first-of-type > button:first-of-type').addEventListener('click', () => { /* Go to profile page */
    window.location.hash = '#profile';
})

document.querySelector('section:first-of-type > button:last-of-type').addEventListener('click', () => { /* Go to scan page */
    window.location.hash = '#scan';
})

document.querySelector('footer > button:first-of-type').addEventListener('click', () => { /* Go to profile page */
    window.location.hash = '#home';
})

document.querySelector('footer > button:nth-of-type(2)').addEventListener('click', () => { /* Go to profile page */
    window.location.hash = '#scan';
})
document.querySelector('footer > button:last-of-type').addEventListener('click', () => { /* Go to profile page */
    window.location.hash = '#profile';
})
```

To remove this all I had to make a few adjustments. 

I had to swap my buttons to a elements as shown below (there are more but im showing this one as an example )
```HTML
            <a href="#profile">
                Profile
            </a>
            <a href="#search">
                Search
            </a>
```

I had to give my sections an id to make them targetable
```HTML
 <section id="search">
```

And I had to change my css styling for the buttons to my newly made 'a' elements.
I had to do it for the ones in the main section and footer
I also had to give my sections a default display of none. Once a section has been targeted by the 'a' element I tell it to show itself by giving it a display flex.

```CSS
footer>a {
    width: 33%;
    height: 10dvh;
}
  
footer>a:hover {
    box-shadow: 0 4px var(--accent-color);
    font-weight: bold;
    font-size: 1.05em;
}
section {
    flex-direction: row;
    flex-wrap: wrap;
    gap: 1em;
    overflow-y: scroll;
    display: none;
}
  
section:target {
    display: flex;
}

section>a,
section>button {
    flex: 1 1 10em;
    background: var(--accent-color);
    height: 3em;
    border-radius: .5em;
    color: var(--text-color);
}
```

By doing this I could delete one of the modules since I don't need to use the function I wrote anymore.

### Extra fixes

#### Home page

After this the home page wouldn't show up. That was because the sections only get displayed once they are targeted. I fixed this by adding the home hash to that page aswell.

```JS
default:
	console.log('default');
	console.log('back to home')
	window.location.hash = '#home';
	break;
```

#### Product page
The product page would not be shown anymore if the hash had the ID in it. I fixed this by hiding the section every time the router function is called. 

```JS
    document.querySelector('section:nth-of-type(3)').style.display = 'none'; 
```

The section will only by shown in the actual fetch of the barcode.

```JS
    fetch(testUrl)
        .then((res) => {
            if (!res.ok) {
                throw new Error(`HTTP error: ${response.status}`);
            }
            return res.json()
        })
        .then((data) => {
            console.log(data)
            disableCamera();
            window.location.hash = `#product/${barcodeValue}`;
/* -> */    document.querySelector('section:nth-of-type(3)').style.display = 'flex'; 
            // show product section ^
            renderProduct(data)
        })
}
```

## Ugly if-else statements

He also pointed towards my checkData function. The way I'm making a fall-back wasn't looking nice so he hinted towards the Nullish coalescing operator which I aplied. it went from

Old
```JS
function checkData(data) {
    if (data.product.product_name === undefined) {
        data.product.product_name = 'Unknown'
    }
    if (data.product.brands === undefined) {
        data.product.brands = 'Unknown'
    }
    if (data.product.name_en === undefined) {
        data.product.name_en = 'Unknown'
    }
    if (data.product.image_front_url === undefined) {
        data.product.image_front_url = ''
    }
    if (data.product.ingredients_original_tags === undefined) {
        data.product.ingredients_original_tags = 'Unknown'
    }
}
```

New
```JS
function checkData(data) {
try {
    data.product.product_name = data.product.product_name ?? 'Unknown';
    data.product.brands = data.product.brands ?? 'Unknown';
    data.product.name_en = data.product.name_en ?? 'Unknown';
    data.product.image_front_url = data.product.image_front_url ?? '';
    data.product.ingredients_original_tags = data.product.ingredients_original_tags ?? 'Unknown';
} catch (error) {
    console.log(error);
}} 
```


## Ugly way of loading the router

I was also told that the way I am loading my router and hashchange function in a wrong way so I changed that aswell

Old
```JS
window.onload = router();
window.addEventListener('hashchange', function () {
    router()
}, false);
```

New
```JS
window.addEventListener('load', router); /* als de pagina laadt, voer dan de router functie uit */
window.addEventListener('hashchange', router, false); /* als de hash verandert, voer dan de router functie uit */
```



