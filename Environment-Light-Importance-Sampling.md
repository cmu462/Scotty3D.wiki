A pixel with coordinate [[media/environment_eq1.png|height=15px]] subtends an area [[media/environment_eq2.png|height=15px]] on the unit sphere (where [[media/environment_eq3.png|height=15px]] and [[media/environment_eq4.png|height=15px]] the angles subtended by each pixel -- as determined by the resolution of the texture). Thus, the flux through a pixel is proportional to [[media/environment_eq5.png|height=15px]]. (We only care about the relative flux through each pixel to create a distribution.)

Summing the fluxes for all pixels, then normalizing the values so that they sum to one, yields a discrete probability distribution for picking a pixel based on flux through its corresponding solid angle on the sphere.

The question is now how to sample from this 2D discrete probability distribution. We recommend the following process which reduces the problem to drawing samples from two 1D distributions, each time using the inversion method discussed in class:

Given p([[media/environment_eq_phi.png|height=15px]], [[media/environment_eq_theta.png|height=15px]]) the probability distribution for all pixels, compute the marginal probability distribution p([[media/environment_eq_theta.png|height=15px]]) = [[media/environment_eq6.png|height=15px]] p([[media/environment_eq_phi.png|height=15px]], [[media/environment_eq_theta.png|height=15px]]) for selecting a value from each row of pixels.
Given for any pixel, compute the conditional probability p([[media/environment_eq_phi.png|height=15px]] | [[media/environment_eq_theta.png|height=15px]]) as [[media/environment_eq7.png|height=15px]].
Given the marginal distribution for [[media/environment_eq_theta.png|height=15px]] and the conditional distributions p([[media/environment_eq_phi.png|height=15px]]| [[media/environment_eq_theta.png|height=15px]]) for environment map rows, it is easy to select a pixel as follows:

Use the inversion method to first select a "row" of the environment map according to p([[media/environment_eq_theta.png|height=15px]]).
Given this row, use the inversion method to select a pixel in the row according to p([[media/environment_eq_phi.png|height=15px]] | [[media/environment_eq_theta.png|height=15px]]).