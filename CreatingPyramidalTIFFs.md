OpenSlide can read [generic tiled TIFF files](http://openslide.org/Generic%20tiled%20TIFF%20format/).  OpenSlide does not require these files to store their image data at multiple resolutions (to be _pyramidal_), but many viewers do.

There are multiple tools that will create a pyramidal tiled TIFF.

### ImageMagick &ge; 6.7.3-8

    convert input.tiff -compress jpeg -quality 90 -define tiff:tile-geometry=256x256 ptif:output.tiff

### VIPS &ge; 7.28

    vips tiffsave input.tiff output.tiff --compression=jpeg --Q=90 --tile --tile-width=256 --tile-height=256 --pyramid

Pay attention that some VIPS version do not work quite well with JPEG, so instead you could use 'deflate', see for instance: http://bugs.debian.org/714984#48

    vips tiffsave input.tiff output.tiff --compression=deflate --tile --tile-width=256 --tile-height=256 --pyramid