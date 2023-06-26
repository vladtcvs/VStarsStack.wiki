# Library tests
## DataFrame
- [x] read
- [x] save
- [x] add channel
- [x] remove channel
- [x] rename channel
- [x] add link between channels
- [x] add params
- [x] add channel options

## Read sources
- [ ] Nikon NEF
- [ ] FITS
- [ ] Jpg
- [ ] Png
- [ ] Tiff
- [ ] SER
- [ ] Video formats
- [ ] raw YUV video

## Stars
- [ ] Detection
- [ ] Cut stars from image
- [x] Build descriptions
- [x] Match stars

## Clusters
- [ ] Build clusters of matched objects from math table

## Merging
- [ ] Simple add
- [ ] Sigma-clippling sum

## Planet map
- [ ] Build planet map from image

## Debayer and other decoding
- [ ] Debayer 
- [ ] Decoding YUV422

## Projections
- [x] Perspective projection
- [x] Equirectangular projection
- [ ] Orthographic projection

## Image movements
- [ ] Sphere movements
- [ ] Flat movements
- [ ] Find movements from clusters
- [ ] Select basic image

## Image pre/post-processing
- [ ] Blur
- [ ] Borders
- [ ] Distorsion fix
- [ ] Normalization
- [ ] NaN mean filter

## Sky models
- [ ] Gradient
- [ ] Quadratic
- [ ] Isoline

## Calibration frames
- [ ] Dark frame
- [ ] "Normal" flat frame
- [ ] Flat frame from multiple images with sky and stars

## Non-star objects
- [ ] Disc detector (for Moon, Venus, etc)
- [ ] Bright objects detector (planets, diffraction images, etc)
- [ ] Surface feature detector and matcher

## Fine shift
- [ ] Test fine shift calculation
- [ ] Test fine shift apply

# Tool tests

- [x] Project configuration
- [ ] "usage" module tests
- [ ] Reading project
