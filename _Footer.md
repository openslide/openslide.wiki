If you want to make Bigtiff image which is exceeds 4gb use this command 

`vips tiffsave src.tif dst.tif --tile --pyramid --Q=100 --compression=lzw --tile-width=1024 --tile-height=1024 --bigtiff=TRUE`
