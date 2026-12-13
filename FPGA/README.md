# Image Acquisition Parameters

This dataset contains TODO images acquired using a FPGA
with different acquisition settings. The purpose is to analyse
the impact results of the YOLOX program when the condicions changes.

## Parameter Description

The following acquisition parameters are considered:

- **Gain:** amplification applied to the sensor signal. Higher gain gives a brighter image but amplifies noise too, because it does not add photons. Lower gain gives a darker, cleaner image.
- **Contrast:** difference between dark and bright levels. High contrast makes darks darker and brights brighter, with more vivid-looking colours. Low contrast flattens the image and blacks turn greyish.
- **Brightness:** constant offset added to all pixel values. High brightness gives a washed-out image with bright areas saturating to white. Low brightness gives a dark image where details in the shadows are lost.
- **Saturation:** colour intensity, without changing brightness. Maximum gives exaggerated colours; minimum gives a greyscale image.

## Acquisition Settings

The following table summarises the tests that we performed.

| Image | Gain      | Contrast | Brightness | Saturation | Avg. confidence     | Description                                                    |
|:-----:|:---------:|:--------:|:----------:|:----------:|:-------------------:|:---------------------------------------------------------------|
| 00    | Default   | Default  | Default    | Default    | 85.7 %              | Reference image with default values                            |
| 01    | Default   | Default  | -10 (MIN)  | Default    | 86.7 % (1 face)     | Very dark image; only 1 face detected                          |
| 02    | Default   | 29 (MAX) | Default    | Default    | 82.2 % (2 faces)    | Darker shadows, brighter highlights                            |
| 03    | Default   | 1 (MIN)  | Default    | Default    | 74.8 % (4 faces)    | Flat, faded image with greyish blacks; lowest confidence       |
| 04    | Default   | Default  | Default    | MAX        | 81.2 % (4 faces)    | Exaggerated, unnatural colours                                 |
| 05    | Default   | Default  | Default    | MIN        | 82.6 % (3 readable) | Greyscale image; detection unaffected                          |
| 06    | 100 (MAX) | Default  | Default    | Default    | 83.2 % (3 readable) | Brighter image with stronger edges                             |
| 07    | 1 (MIN)   | Default  | Default    | Default    | 82.8 % (4 faces)    | Slightly darker image, close to default                        |
| 08    | Default   | Default  | 14 (MAX)   | Default    | 84.6 % (3 readable) | Washed-out image with bright ceiling and faded colours         |

Table: Acquisition parameters modified in each test and average YOLOX face-detection confidence.

