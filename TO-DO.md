
* <del> look at Song notebook and SMF with Illustris
* <del> SMF figure for Illustris + TNG
* <del> masking
* <del> look at galaxies which dip in 1D profile at low r
* <del> different ways of counting total galaxy mass for each simulation. Maybe use mass out to 300kpc.
* <del> calculate 2D aperture masses and compare to 1D.
* <del> check that catalog mass only includes central galaxy.
* look at baryon fraction as a function of halo mass. seems to be most important for agn feedback in hydro sims
* <del> match sims and hsc by number density
* <del>add HSC curve of growth
* <del> M_halo matching for Illustris and TNG
* <del> dropping profiles with fuzz (no difference)
* check extrapolation again
*<del> M_{halo} vs. M_{30}, M{10}
* <del>change M_{halo} bins: 4 with M_{halo} > 13
* compare lensing signals directly between the data and the sims. For this we need a sub-sampling of the DM particles for TNG and Illustris
* >reorganize `get_masses_iso` to make it more modular: add modules for 1D masses (10,30,100,500,800), 2D masses (10,30,100,500,800), extrapolated masses (300,500,800,1000), defined masses (cat, post, post+icl); output separate numpy arrays for each with labels for each column (always)
* choose TNG galaxies with similar slope to HSC and pick those to determine extrapolation range

## TO add to code:
* <del> separate scripts (1 to run isophote fitting on all galaxies and output iso files, 1 to use iso files to plot)
* way to plot isophote maps from output files
* <del> for 2D masses, always select object closest to center
* more flexibility with components and projection
* <del> clean up functions to extract masses and isos.make get_masses_isos() more modular (e.g. so that we can extract 2D masses without running everything all over)
* function to make plots so that everything is the same and don't have to copy and paste each time

## TO add to paper:
* <del> SMF figures 
  * SMF figures description in paper (8.3)
* <del> surface brightness profiles in 2 mass bins + curve of growth in 1. for Illustris+TNG x 5 to fill in.
* <del> satellite tests (6.1)
* Compare mass values. Write in the draft the typical difference between the two. And get the mean difference for all the galaxies, and put that number in the paper. (7.1)
* blue things in paper
* add extrapolation compared to true profile plots

### Modify plots
* "The running medians in the plot seem off to me. Namely, they do not seem to represent the actual behavior of the underlying points.
 If the samples are incomplete below 10^13 Msun, no need to draw bins below this limit. So just do e.g. 0.2 dex bins starting at 10^13 Msun.
Be careful with where you put the x and y of your bin: given a bin in M_halo, y = median(M100kpc in that bin) and x = median(M_halo in that bin). The median over the x values in a bin is usually much smaller than the geometric mean of the bin." (Annalisa email 7/18/18)
*  "accompany the stellar mass profiles always with the stellar shape profiles to provide guidance as to the degeneracy between "how much mass there is" and "how it is distributed along the major axis". " (Annalisa email 7/18/18)
* "every plot was shown together with a bottom subpanel showing the ratios between the sims and the HSC data, otherwise it is hard to obtain a quantitative idea of the (dis)agreement." (Annalisa email 7/18/18)
* add error bars to main figure (m_halo vs m_100)
### Future papers:
* projection effects