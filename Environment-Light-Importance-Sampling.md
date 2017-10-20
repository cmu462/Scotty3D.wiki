A pixel with coordinate $\theta=\theta_0$ subtends an area $\sin \theta \, d\theta \, d\phi$ on the unit sphere (where $d\theta$ and $d\phi$ the angles subtended by each pixel -- as determined by the resolution of the texture). Thus, the flux through a pixel is proportional to $L \, \sin \theta$. (We only care about the relative flux through each pixel to create a distribution.)

Summing the fluxes for all pixels, then normalizing the values so that they sum to one, yields a discrete probability distribution for picking a pixel based on flux through its corresponding solid angle on the sphere.

The question is now how to sample from this 2D discrete probability distribution. We recommend the following process which reduces the problem to drawing samples from two 1D distributions, each time using the inversion method discussed in class:

Given p($\phi$, $\theta$) the probability distribution for all pixels, compute the marginal probability distribution p($\theta$) = $\sum_{\phi}$ p($\phi$, $\theta$) for selecting a value from each row of pixels.
Given for any pixel, compute the conditional probability p($\phi$ | $\theta$) as $\frac{p(\phi, \theta)}{p(\theta)}$.
Given the marginal distribution for $\theta$ and the conditional distributions p($\phi$ | $\theta$) for environment map rows, it is easy to select a pixel as follows:

Use the inversion method to first select a "row" of the environment map according to p($\theta$).
Given this row, use the inversion method to select a pixel in the row according to p($\phi$ | $\theta$).