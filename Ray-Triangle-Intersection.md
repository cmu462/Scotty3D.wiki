TODO: Mathify math

Given a triangle defined by points $\mathrm{p_0}$, $\mathrm{p_1}$ and $\mathrm{p_2}$ and a ray given by its origin $\mathrm{o}$ and direction $\mathrm{d}$, the barycentrics of the hit point as well as the t-value of the hit can be obtained by solving the system:

[[media/triangle_eq1.png|height=100px]]

Where:

[[media/triangle_eq2.png|height=100px]]

This system can be solved by Cramer's Rule, yielding:

[[media/triangle_eq3.png|height=100px]]

In the above, $\begin{vmatrix} \mathrm{a} & \mathrm{b} & \mathrm{c} \end{vmatrix}$ denotes the determinant of the 3x3 with column vectors $\mathrm{a},\mathrm{b}, \mathrm{c}$.

Note that since the determinant is given by: [[media/triangle_eq4.png|height=35px]], you can rewrite the above as:

[[media/triangle_eq5.png|height=100px]]

Of which you should notice a few common subexpressions that, if exploited in an implementation, make computation of t, u, and v substantially more efficient.

A few final notes and thoughts:

If the denominator $(\mathrm{e_1} \times \mathrm{d}) \cdot \mathrm{e_2}$ is zero, what does that mean about the relationship of the ray and the triangle? Can a triangle with this area be hit by a ray?
Given $u$ and $v$, how do you know if the ray hits the triangle?
Don't forget that the intersection point on the ray should be within the ray's `min_t` and `max_t` bounds.