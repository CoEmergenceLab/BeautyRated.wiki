## Aesthetic Evaluation

The format for the the Beauty aesthetic evaluation model is listed below, with a few examples from the actual dataset

|  ID |  IMAGE |  RATING (0-100) |
|---|:---:|---:|
| 1 | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3455.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3455.JPG" alt="drawing" width="60" height="40" alt="DSC_3455.JPG" title="DSC_3455.JPG" /></a> | 41 |
| 2  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3457.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3457.JPG" alt="drawing" width="60" height="40" alt="DSC_3457.JPG" title="DSC_3457.JPG" /></a> | 46 |
| 3  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3459.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3459.JPG" alt="drawing" width="60" height="40" alt="DSC_3459.JPG" title="DSC_3459.JPG" /></a> | 43 |
| 4  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3460.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3460.JPG" alt="drawing" width="60" height="40" alt="DSC_3460.JPG" title="DSC_3460.JPG" /></a> | 43 |
| 5  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3461.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3461.JPG" alt="drawing" width="60" height="40" alt="DSC_3461.JPG" title="DSC_3461.JPG" /></a> | 43 |
| 6  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3464.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3464.JPG" alt="drawing" width="60" height="40" alt="DSC_3464.JPG" title="DSC_3464.JPG" /></a> | 86 |
| 7  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3465.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3465.JPG" alt="drawing" width="60" height="40" alt="DSC_3465.JPG" title="DSC_3465.JPG" /></a> | 78 |
| 8  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3466.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3466.JPG" alt="drawing" width="60" height="40" alt="DSC_3466.JPG" title="DSC_3466.JPG" /></a> | 94 |
| 9  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3468.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3468.JPG" alt="drawing" width="60" height="40" alt="DSC_3468.JPG" title="DSC_3468.JPG" /></a> | 62 |
| 10  | <a href="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3469.JPG" target="_blank"><img src="https://ccastellanos.com/wp-content/gallery/beauty/DSC_3469.JPG" alt="drawing" width="60" height="40" alt="DSC_3469.JPG" title="DSC_3469.JPG" /></a> | 73 |

## Variational Autoencoder (VAE) / Recurrent Neural Network (RNN) / Controller
The dataset used by the VAE is simply the time-lapse images, while the controller model also includes actions: the attract/repellent used, it's amount, concentration and location on the plate where it was dropped. As shown below, each action has its own id, which corresponds to a particular combination of these elements.

