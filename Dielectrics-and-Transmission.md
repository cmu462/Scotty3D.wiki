## Fresnel Equations for a Dielectric

The Fresnel Equations (another link here) describe the amount of reflection from a surface. The description below is an approximation for dielectric materials (materials that don't conduct electricity). In assignment 3 you're asked to implement a glass material, which is a dielectric.

In the description below, $\eta_i$ and $\theta_i$ refer to the index of refraction of the medium containing an incoming ray, and the zenith angle of the ray to the surface of a new medium. $\eta_t$ and $\theta_t$ refer to the index of refraction of the new medium and the angle to the surface normal of a transmitted ray.

The Fresnel equations state that reflection from a surface is a function of the surface's index of refraction, as well as the polarity of the incoming light. Since our renderer doesn't account for polarity, we'll apply a common approximation of averaging the reflectance of polarizes light in perpendicular and parallel polarized light:

$$F_r = \frac{1}{2}(r_{\parallel}^2 + r_{\perp}^2)$$

The parallel and perpendicular terms are given by:

$$r_{\parallel} = \frac{\eta_t \cos \theta_i - \eta_i \cos \theta_t}{\eta_t \cos \theta_i + \eta_i \cos \theta_t}$$

$$r_{\perp} = \frac{\eta_i \cos \theta_i - \eta_t \cos \theta_t}{\eta_i \cos \theta_i + \eta_t \cos \theta_t}$$

Therefore, for a dielectric material, the fraction of reflected light will be given by $F_r$, and the amount of transmitted light will be given by $1-F_r$.

## Distribution Function for Transmitted Light

We described the BRDF for perfect specular reflection in class, however we did not discuss the distribution function for transmitted light. Since refraction "spreads" or "condenses" a beam, unlike perfect reflection, the radiance along the ray changes due to a refraction event. In your assignment you should use Snell's Law to compute the direction of refraction rays, and use the following distribution function to compute the radiance of transmitted rays. We refer students to Pharr and Humphries for a derivation based on Snell's Law and the relation $d\Phi_t = (1-F_r)d\Phi_i$ (or encourage students to attempt a derivation on their own).

$$f(p,\omega_t, \omega_i) = \frac{\eta_t^2}{\eta_i^2}(1-F_r)\frac{\delta(\omega_i - T(\omega_t, \mathbf{n}))}{|\cos \, \theta_i|}$$