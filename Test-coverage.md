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
- [x] Detection
- [ ] Cut stars from image
- [x] Build descriptions
- [x] Match stars

## Clusters
- [x] Build clusters of matched objects from match table

## Merging
- [x] Simple add
- [x] Simple mean
- [x] Kappa-Sigma sum

## Planet map
- [ ] Build planet map from image

## Debayer and other decoding
- [ ] Debayer 
- [ ] Decoding YUV422

## Projections
- [x] Perspective projection
- [x] Equirectangular projection
- [x] Orthographic projection

## Image movements
- [x] Sphere movements
- [x] Flat movements
- [x] Find movements from clusters
- [x] Select basic image

## Image pre/post-processing
- [ ] Blur
- [ ] Borders
- [ ] Distorsion fix
- [x] Normalization
- [ ] NaN mean filter

## Sky models
- [x] Gradient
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
- [x] Test fine shift calculation
- [x] Test fine shift apply

# Tool tests

- [x] Project configuration
- [ ] "usage" module tests
- [ ] Reading project
