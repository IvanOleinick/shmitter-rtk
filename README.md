# React Redux Profile

This React exercise shows how several components respond to the same Redux state. Changing an avatar updates every place that displays it.

- Click the avatar to enter an image URL, or right-click it to edit the display name.
- Click **Followers** or **Following** to increase the counter. Right-click to decrease it. Both counters stop at zero.

The [root reducer](src/reducers/rootReducer.js) combines the profile and counter state.

## Run locally

With Node.js 22.20 and npm, run these commands from the project root and open the local URL printed by Vite.

```sh
npm ci
npm run dev
```
