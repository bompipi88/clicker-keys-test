# Clicker Key Tester

A one-page site that shows which keyboard key each button on a Bluetooth clicker sends.
It has no build step or dependencies. Results stay in your browser.

## Use

1. Pair the clicker in the device's Bluetooth settings. The page does not pair it.
2. Open the page and press each button.
3. Name the buttons in the mapping table, and copy the generated `keydown` code if you need it.

Camera shutter remotes often send Volume Up, which many devices handle before the browser sees it.

## Host on GitHub Pages

1. Create a GitHub repository and put `index.html` at its root.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open `https://<username>.github.io/<repository>/` after a minute or so.
