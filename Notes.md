## 2020

- 4/10: Next Steps to take: 
   - email coauthors?
   - Change outskirts plot?
   - Add assumptions in intro. add cosmology from asap sample (smdpl)
   - ask song about HSC mass definitions and h factors
   - send alexie a draft of email to coauthors
- 4/16
   - fix profiles in repo on GitHub
   - "we're in the process of updating the figures " email to collaborators
   - send annalisa HMF figure (after getting errors from enia)
   - ask enia for sample variance error bars for HMF 
   - tinker HMF in both cosmologies

- 4/30
   - remove M30
   - check scatter figures
   - review figure 10 in Alexie paper to see if differences in shmr match differences in SMF
   - bin SMDPL catalog by 2D halo mass and check true mass distributions
   - check if selecting TNG sample that matches ^ changes DS signal, then profile too

## 2019
* 3/12: conda environment on my laptop started giving me errors after a long time of not using. decided to create new environment and errors went away.
* 3/13: more errors when plotting kdes with seaborn. cloned root conda into hsc_hydro4 and now it seems to work

## 2018
* 1/18: No need for bootstrapping errors in SMFs, Poisson error is enough. Bootstrapping would need to be done along different areas in the sky to account for mass fluctuations, as with DS pipeline, not just within sample.
* 2/21: Integrated mass was WAY larger than catalog mass. Removed `ellipOut['sma']=ellipOut['sma']*pix` from `galSBP.py` which I had added at some point. Seems to be fixed now.
* 2/22: Mass-offset may be due to missing integration at center of galaxy which is not properly summed by profile fitting.
* 3/30: stellar mass in illustris per particle: initial particle mass times mass loss function.
    - Make sure to describe in paper what stellar mass is.
    - Benedikt will send histogram version: no smoothing applied to maps to prevent mass discrepancies.
    - will add number of particles in subhalo.


* 4/13: iso ellipses were off by 90 degrees from galaxy, so I changed the definition in calling galSBP to `theta* -180. / np.pi` (added negative sign)
* 4/17: in iso table, `sbp = -2.5 * np.log10(intens / exptime / (pix_arcsec ** 2)) + zeropoint`
* 5/16: power law fit with constant (`c0 + x**m * c`), often fails (produces nan or does not converge), so we use power law without constant (`x**m * c`)
* 6/20: <del> modified `galSBP.py` in **_kungpao_** to allow for variable sigma clipping</del> (already exists in Song's code)
* 9/13: turns out for the extrapolated mass, I have been summing integration (from 100 to r) + measured (from 0 to 100). Previously I thought I was measuring out to 50, and integrating from 50.
* 9/19: ellipticity in HSC measured with flux-weighted average of mid region (10-100kpc). ellipticity profiles with stage 2. Check slack and email for Song's response to Annalisa on circular apertures.



## 2017
* 12/6: modified `galSBP.py` in **_kungpao_** to include pixel scale multiplied in `sma` column of output file
* 12/7: took 2.5 hours to run on all Illustris+TNG galaxies (574)

