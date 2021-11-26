The GRRR website contains a changing background color based on the color of a module that is currently in view. This switch of a color can be a hit on performance. This page explains a few choices that are made.

## JS performance
We thought that the performance of the JS (tracking the inView blocks in an array) could be a hit on performance, but it turned out that this wasn't a heavy process. This was tested by doing a performance test of the background change with the CSS and JS, and again with only the JS and that showed that the JS wasn't a problem.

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
It would be preferred to change a CSS custom-property. As you can see in the image with changing the custom property there's an extra task that takes 20.5ms when the animation starts. In the green bar at the top you can see that that task makes the frame-rate drop.

![Screenshot 2021-11-25 at 17 11 09](https://user-images.githubusercontent.com/59770136/143474484-26b9d8d9-44bc-4fb3-9452-1b7893e06baf.png)

## Adjusting the opacity instead of the background color
Performance wise I believe that adjusting the opacity works better than changing the background color. The quality of the animation also doesn't go down (which was a concern). You can see that the Painting part in the Summary takes less time, which contains the repainting of the pixels. Also the System takes way less time which contains GPUTask (which may be responsible for rendering the background-color change?).

<img width="920" alt="Screenshot 2021-11-26 at 11 48 15" src="https://user-images.githubusercontent.com/59770136/143569313-8462a84e-ff5f-4d9c-bf6c-cd2ce29cc94f.png">

## Conclusion
Using the opacity may be the best performant, but I think it's cleaner to just change the background-color in CSS with JS. I think that changing the background color performs well enough, but if that's not the case we should use the opacity version. 




