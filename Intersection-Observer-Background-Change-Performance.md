The GRRR website contains a changing background color based on the color of a module that is currently in view. This switch of a color can be a hit on performance. This page explains a few choices that are made during coding.

## Change CSS properties vs. change direct CSS styling
```js
// Change CSS property
document.documentElement.style.setProperty(
  "--backgroundColor",
  activeBackground || "var(--defaultColor)"
);

// Change direct CSS
main.style.backgroundColor = activeBackground || "var(--defaultColor)";

```
It would be preferred to change a CSS custom-prope. As you can see in the image with changing the custom property there's an extra task that takes 20.5ms when the animation starts. In the green bar at the top you can see that that task makes the frame-rate drop.

![Screenshot 2021-11-25 at 17 11 09](https://user-images.githubusercontent.com/59770136/143474484-26b9d8d9-44bc-4fb3-9452-1b7893e06baf.png)

## g
