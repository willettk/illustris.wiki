The original file of galaxies included in GZ-Illustris is [here](https://github.com/willettk/illustris/blob/master/directory_catalog_135.txt). That list contains:

* subdirectory number (eg, 000) where data was stored
* subhalo ID (eg, 1) - unique galaxy ID
* log of the stellar mass (in M_sun)

*Below - Kyle's questions to Paul Torrey on how mass is measured in Illustris*

I tried to match the file above against the data on the [Illustris API](http://www.illustris-project.org/data/docs/api/), and didn't get exactly the same numbers. For example, taking subhalo 231881:

- In the original list, this subhalo had log(M) = 10.2352
- In the [data from the API](http://www.illustris-project.org/api/Illustris-1/snapshots/135/subhalos/231881/), there are lots of different masses, but none of the fields matched exactly:

* `mass`:1.31226,
* `mass_log_msun`: 10.272921850954038
* `mass_stars`:1.26112

So two main questions:

1. What was the exact selection used to make the original set of 6,891 subhaloes for the Galaxy Zoo sample?
2. Can that selection be repeated on the API now (and if so, what fields/limits should one use)?

*Paul's response*

First off, however, you picked a super funky system!!! This is a fairly rare system, but should potentially be flagged out of GZ. The reason is that this is a subhalo, embedded deeply within its parent halo. You can tell this by looking at its image, where you'll see it's a close pair.

This isn't intrinsically a problem, except that our halo finder (and any halo finder, for that matter) struggles to figure out "galaxy membership" for the constituent gas, stellar, and DM particles. For this reason, `mass`, `mass_stars`, and `mass_log_sun` are all fairly close, but they shouldn't be in general. In the explanation I'm about to give you should bear this in mind, but everything I explain below is generally true and should make even more sense for other systems.

Now, the "natural" unit system for our simulations is
10^10 M⊙/h

where h=0.704. So, if I take `mass_stars`, this actually is equal to

M⋆ = 10^10 * (1.26112 / 0.704) = 1.79×10^10 M⊙
or
log(M⋆) = 10.25 ≈ 10.24

Looking at the `mass` and `mass_log_msun` fields, this is actually referring to the total mass of the system, including DM, gas, etc., These have a (consistent) value of

M_tot = 10^10 * 1.31226 / 0.704 = 1.86×10^10 M⊙
or
log(M_tot) = 10.27

The fact that 10.24 ~= 10.25 is a result of round off error, which I could track back further but isn't worth the time. The fact that 10.25 ~= 10.27 is a result of this being a super-funky system, which has almost no DM associated with it (it's all been associated with its slightly more massive companion). If we redid this same calculation for any other system, we'd find that the stellar mass is much (much!) less than the DMmass.


So: how should you proceed? To obtain stellar masses I would use:

M⋆ = 10^10 * `mass_stars` / 0.704

*Kyle's reply (unanswered as of 18 May 2016)*

Thanks for the detailed reply - that's cleared up many of my questions. I did figure out the conversion using h by trial-and-error, but very glad to see that it matches what you have above. 

I used the data from the Illustris API to do a quick comparison to the SDSS images we already classified in GZ2, to see what comparisons we'll potentially be able to make on morphology. The luminosities and sizes of the galaxies seem to be fairly well-matched.

![](https://raw.githubusercontent.com/willettk/illustris/master/plots/hist_compare_gz2.png)

The stellar mass cutoff is quite sharp, though, and distinctly different than the magnitude-limited SDSS sample. 15% of the GZ2 galaxies have M_star < 10^10 M_sun, so those have no clear comparison. At the high-mass end, there are no galaxies in our SDSS sample (I'm using MPA-JHU stellar masses) above 10^12.85 M_sun. The Illustris galaxies, on the other hand, have quite a lot of halos above 10^13; the massfunction doesn't drop off at the high-end nearly as fast as in the observed sample. Is this an issue you've looked at in your own papers?