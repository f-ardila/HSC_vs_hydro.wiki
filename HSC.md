# Sample
* Using only spectroscopic redshifts between 0.3 < z < 0.5
* log M* > 11.2
* catalog updated April 20th (there was a bug in conversion from light to mass)
  * everything changed a little bit, but not too much


# Weak lensing
-------------
## Halo mass for HSC galaxies.  
* It is not exactly accurate to say they are from weak lensing measurements as individual WL mass is not possible.  They are actually the predictions of our best-fit empirical model that uses stellar mass functions of different aperture masses, and a series of high-S/N WL profiles in different M100-M10 bins as observational constraints.  The model is based on the UniverseMachine model and the SMDPL dark matter simulation.  So we can assign halo mass to HSC galaxies based on their location on the M100-M10 plane (using scaling relation or random forest regressor).  SMDPL provides different definitions of halo mass, including Mvir, M200c, M200m.  I think the one we are plotting is the Mvir, but it is trivial to change to others. 

* The uncertainties from HSC side come in two-fold:  1) the uncertainties of model parameters;  2) for a given model, there is still scatter of Mvir at given M100-M10 position, typically between 0.1-0.2 dex.  

I agree that we should take these uncertainties into account and there are better ways to perform the comparison.  Instead of using median in bins, we could fit Mvir-M100kpc relation with uncertainties accounted for, in the Mvir range where both sides have good completeness.  I will chat with Alexie and Felipe about this.  (Song email reply to Annalisa 7/19/18)