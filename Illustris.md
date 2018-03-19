# Data
* 339 galaxies with log(M)>11.2
* 2 galaxies raised error in fitting isophotes (9 and 142)

## Pixel scale
* `stellar_map_size` (previously called `map_stars_size`) indicates the physical length on *EACH* side of the center. i.e. 300kpc means 600x600 kpc map
* `stellar_map_np` (previously called `map_stars_npixel`) indicates the number of pixels in each dimension i.e.  200 pixels means 200x200 pixel map
* therefore, pixel scale = 2*`stellar_map_size`/`stellar_map_np`
* for `galaxies_orig_11.2.hdf5`, pixel scale = 5.0 kpc/pixel, `stellar_map_size` = 500., `stellar_map_np` = 200
