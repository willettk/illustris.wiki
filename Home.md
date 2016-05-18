# Galaxy Zoo: Illustris

This is intended to be a repository for information on sample selection, image creation, results, software, analysis, and most everything related to the visual classification of simulated galaxies from the [Illustris project](http://www.illustris-project.org/) on the [Galaxy Zoo](http://www.galaxyzoo.org) platform. 

## Description

The goal of this data set is to do large-scale visual classification on sets of fully-simulated galaxies for the first time, using data from the Illustris set of simulations. This will allow us to:

* test whether the Illustris simulations match the observed morphological distributions (likely from GZ2)
* correlate present-day morphology with merger history, dark matter halo mass, and many other parameters directly observable from the simulations
* generate a better set of potential calibration galaxies for high-redshift GZ catalogs (Hubble/CANDELS)
* examine how morphological classification depends on angle of orientation to the observer
* measure the effect of "distraction bias" based on different backgrounds
* etc.

Images were added to the Galaxy Zoo website (version 4) on 09-21-2015 and finished on 04-07-2016. They were shown randomly with a retirement limit of 40 classifications per galaxy. If research goals permit, intelligent subject selection and retirement would be useful to attempt with this dataset. 

## Simulations

Generation of the images was led by Paul Torrey (MIT/Caltech), Greg Snyder (STScI), and Cameron McBride (CfA). 

There is a robust Illustris API available at [http://www.illustris-project.org/data/]. Access to an API key is free, as long as you sign up with an email address. 

A description of how the synthetic images were made is in [Torrey et al. (2015)](http://labs.adsabs.harvard.edu/adsabs/abs/2015MNRAS.447.2753T/). The dark matter simulation in Illustris has "star particles" in each of the subhaloes; they use stellar population synthesis models to generate SEDs, and then uses the radiative transfer code SUNRISE to propagate the expected photons, account for obscuration, generate images with arbitrary fields-of-view, orientation angles, and camera positions, and then convolve the spectra with the _grz_ filters in SDSS. 

The final images are of galaxies whose properties in the simulation have been evolved all the way to redshift `z=0`. However, since this would mean that a "true" `z=0` image would take up the entire sky, the pixel scale of the images is set so that it appears as if it were at `z=0.05`. For the SDSS angular resolution, this means the 424x424 images have a pixel scale of roughly 0.05-0.10 arcsec/pixel after being convolved with a PSF of FWHM = 1.0 arcsec (so a little bit better than the average seeing in DR7, which was about 1.4 arcsec). The backgrounds are chosen from real SDSS images with the artificial galaxy inserted; fields are randomly selected, but avoid bright stars that would saturate the image. No real redshift information is taken into account regarding the placement of foreground/background objects.

The units on all the synthetic images are in nanomaggies, with an AB zero-point of 22.5 and using cosmology of H_0 = 70.4, Ω_M = 0.2726, Ω_Λ = 0.7274.

## Classification scheme

### Question tree

Since these are all images of galaxies evolved to redshift z=0 (but placed in images so that they appear at an apparent redshift of z=0.05), they are most directly applicable to the Galaxy Zoo 2 decision tree. If we wanted to analyze the impact of clumpy morphologies in the system, we could use the GZH decision tree and compare it to the SDSS Stripe 82 data. There'd be a clear advantage, since a quick glance at many z=0 Illustris galaxies reveal clumpy features. However, the comparisons to real galaxies would be much smaller; GZ2 has 252,750 galaxies in the main spec-z samples; GZH Stripe 82 only has 21,522 galaxies. So we'd be looking at a factor of 10 decrease; the imaging is deeper, but there would be rarer morphology categories that likely wouldn't be well-represented in the GZH data. 

Question trees:

*  [GZ2 ("sloan")](https://github.com/zooniverse/Galaxy-Zoo/blob/master/app/lib/sloan_tree.coffee)
*  [GZH ("ferengi")](https://github.com/zooniverse/Galaxy-Zoo/blob/master/app/lib/ferengi_tree.coffee)


## Sample selection

Images were selected from Illustris-1. This is the main high-resolution simulation, which includes the full physics model, plus both baryons and dark matter. The total size of the simulation is in a cube of 106.5 Mpc on a side. Galaxies (referred to as "subhalos" in the Illustris data model) are all sources matching:

* mass_stars > 10.0

Note that in the Illustris metadata, masses are measured in units of 10^10 M_sun/h. So all values of mass have to be multiplied by h (assumed to be 0.7 for our purposes). See [here](https://github.com/willettk/illustris/wiki/Sample-selection) for more detail.

There are a total of 6,891 unique subhaloes (galaxies) selected for this sample. Each galaxy has images in 4 orientations set at the vertices of a tetrahedron with the subhalo at the center. Those images are then each set against 4 different backgrounds. This means that each galaxy appeared 16 times, for a total of 110,256 images put into Galaxy Zoo. 

The sample is selected in a distinctly different way than GZ2, which was flux and size-limited, as well as a mild redshift cutoff. The Illustris galaxies have a sharp mass cutoff at 10^10 M_sun, while GZ2 goes down to at least 10^7; however, Illustris also has many more massive galaxies above 10^12 M_sun than are seen in SDSS, extending all the way up to 10^14. The sizes of the galaxies (measured by the half-mass radius for Illustris and Petrosian 50% for SDSS) are comparable; the Illustris galaxies are slightly larger, but that may be a consequence of using slightly different mass metrics as comparisons. The average star formation rate in the Illustris galaxies is higher, as very few galaxies have SFR = 0. The SDSS galaxies have a significantly higher number of SFR=0 galaxies, likely due to the requirement of detecting emission lines above the noise in real observations. The absolute magnitudes (in r-band) of the two samples have very similar medians and ranges.

### Important notes

In order to use this data sensibly, as with all Galaxy Zoo results, you *must* recognize the following points.

* just because an object has been selected for the Illustris sample does not mean that it is sufficiently bright and resolved for morphological analysis,
* there will certainly be biases as a function of luminosity, size and redshift,
* the different questions will have different biases and reliabilities for a given luminosity, size and redshift,
* therefore, you should always test for potential biases and ensure that your results are robust,
* the questions are not all independent; you should consider the whole question tree when selecting a specific type of galaxy or control sample,
* the weighted_fractions should be used as they remove the effect of 'bad' users (but do not penalize careful users).

*Warning!*
Although this data is neatly presented in a table _it is not at all well understood_. It needs to be tested, calibrated and tested some more before it can be used for science.  As many of you are observational astronomers, an appropriate analogy is that the simulation is akin to a new instrument on a telescope.  This dataset represents the first raw images from that instrument (in our case we have already done an entire survey!).  The next steps are quality control and calibration: mapping the bad pixels, removing distortions, flat-fielding, measuring the gain, read noise, non-linearities, determining the zero-point.  All of these procedures are reasonable analogies for the various steps that must now be taken with the GZ2 data.  Obviously the goal is science, and we should get to that as quickly as we can, but if we haven't done the necessary checks and calibrations along the way then we could end up being very embarrassed.

Please discuss queries, problems or clever solutions with the team via GZTEAM@JISCMAIL.AC.UK, the [old GZ wiki](http://plan.zooniverse.org/projects/galaxyzoosci/), and this Github repo and wiki. Let's keep learning from our mutual experiences.

People involved in GZ-Illustris (please add your name if you want to be involved):

Galaxy Zoo:

* Kyle Willett (UMN)
* Lucy Fortson (UMN)
* Claudia Scarlata (UMN)
* Hugh Dickinson (ISU/UMN)
* Chris Lintott (Oxford)
* Karen Masters (Portsmouth)

Illustris:
* Paul Torrey (MIT/Caltech)
* Greg Snyder (JHU)
* Cameron McBride (CfA)

...