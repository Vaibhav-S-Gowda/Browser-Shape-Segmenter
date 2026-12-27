# Built a Browser Shape Segmenter

> Shape Segmenter places a clean foreground mask beside each noisy circle or rectangle, so you can see the model separate the shape from isolated bright pixels in your browser.

## System Architecture

![System Architecture](assets/system%20design.svg)

## End Goal
- A synthetic image generator that creates noisy circles or rectangles with exact pixel masks.

- A trained segmentation CNN that uses neighboring pixels to suppress isolated bright noise. Its IoU score shows how closely the predicted mask matches the target.

- A public browser demo on GitHub Pages where ONNX Runtime Web renders predicted masks through WebAssembly without a paid backend.

- Add a confidence slider that shows how different decision thresholds change the predicted mask.
