Steel infrastructure, including steel-cased wells, is present in many
subsurface settings of interest for electromagnetic (EM) methods, with
applications spanning carbon capture and storage, geothermal, and
well-integrity monitoring. Steel casings are highly conductive and have a
substantial magnetic permeability ($\mu \sim 50$–$150\,\mu_0$), which
together create challenges for forward simulation and inversion. A
practical strategy is to "upscale" a hollow casing to a solid cylinder
with effective physical properties suitable for use on a coarser mesh or
on mesh edges. In previous work, we posed this as an inverse problem and
showed that the upscaled conductivity and permeability are
frequency-dependent: at low frequencies, the upscaled conductivity
preserves the product of conductivity and cross-sectional area, while at
high frequencies it saturates near the true casing conductivity.

In this contribution, we develop the picture further with two new
components. First, we derive an analytical rule for the low-frequency
upscaling of magnetic permeability that depends on the casing geometry.
Together with the cross-sectional-area rule for conductivity, this gives
a closed-form expression for the physical properties of a solid cylinder
in the low-frequency regime, and we show that the high-frequency limit
again saturates at the true casing values. Second, we examine the
transition zone between these limits, which is controlled by the ratio
of the skin depth to the casing wall thickness. The behaviour in this
regime, including a characteristic overshoot of the effective
conductivity and permeability above their static values, can be
explained using an impedance-matching argument between the hollow and
solid cylinder geometries.

These analytical rules-of-thumb make it easier to translate between
fine-scale and coarse-scale meshes in full 3D simulations, and they have
implications for time-domain modelling, where the frequency dependence of
the upscaled properties translates into time-varying effective values.
