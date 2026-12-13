# Image Acquisition Parameters

This dataset contains 4 images acquired using a Boat PRO
with different acquisition settings. The purpose is to analyse
the impact results of the program when the condicions changes.

## Parameter Description

The following acquisition parameters are considered:

- **Voltage (v):** Light source voltage.
- **F-stop (f/N):** Aperture setting of the lens, which controls
  the amount of incoming light and the depth of field.
- **Working Distance (WD, cm):** Distance between the front
  of the lens and the object being photographed.
- **Focal Length (FL, mm):** The size of the lens.
- **Polarizing filter:** Whether or not it was used.

## Acquisition Settings

The following table summarises the test that we do.

| Image    | Voltage (v) | F-stop  | WD (cm) | FL (mm) | Polarizing filter | Description                        |
|----------|-------------|---------|---------|---------|-------------------|------------------------------------|
| 01       | 17.1        | 18      | 22      | 12      | NO                | The program work                   |
| NO PHOTO | 17.1        | Change | 22      | 12      | NO                | With any change, it stops working. |
| NO PHOTO | 17.1        | 18 | Change      | 12      | NO                | With any change, it stops working. |
| 02       | 17.1        | 4       | 22      | 12      | YES               | The program work                   |
| 03       | 24 (MAX)    | (MAX)   | 22      | 12      | YES               | The program work                   |
| 04       | 24 (MAX)    | (MAX)   | 44      | 35      | NO                | The program work                   |


