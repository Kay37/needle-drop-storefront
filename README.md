# Needle Drop storefront

This is the website for Needle Drop, an online record shop where customers can browse records, CDs, and music accessories. It's styled after a hole-in-the-wall, brick and mortar record store.

![The Needle Drop home page with a brick header, a striped awning and records with gold price stickers](https://raw.githubusercontent.com/Kay37/needle-drop-api/main/screenshots/store-home-page.png)

The API (the backend) is in its own repo, and its README has the full story: [needle-drop-api](https://github.com/Kay37/needle-drop-api).

## How to open it

1. Set up and start the API first. The steps are in the [API's README](https://github.com/Kay37/needle-drop-api#setup).
2. Clone this repo and open the folder in IntelliJ.
3. Open `index.html` in a browser from IntelliJ. The store looks for the API at `http://localhost:8080`.

## What I changed

The website started as class starter code. I added:

- A Checkout button on the cart page, with a message that says if the order worked
- The Needle Drop look: a painted sign, a brick header, a striped awning, and gold price stickers
- A fix for the "Loading categories failed" message. The categories could come back before the home page was ready, so now the store waits for the page first
- A fix for the second price slider, which said "Minimum" when it sets the maximum
