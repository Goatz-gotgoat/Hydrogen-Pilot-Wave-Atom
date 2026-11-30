What it shows

Stationary states (the density does not change, so no light is emitted)

State	Shape	Particle motion
1s	Sphere, densest at the nucleus	None (ψ is real)
2p, m=0	Dumbbell along z, with a nodal plane	None
2p, m=+1	Ring around z	Circulates; angular momentum ħ
3d, m=0	Two lobes plus an equatorial torus	None
3d, m=+2	Flattened ring	Circulates; angular momentum 2ħ

Superpositions (the density oscillates, which is how atoms emit light)

State	Transition	Period	Light emitted
(1s + 2p, m=0)/√2	Lyman-α, linear dipole	0.41 fs	121.6 nm (ultraviolet)
(1s + 2p, m=+1)/√2	Lyman-α, rotating dipole	0.41 fs	121.6 nm, circularly polarized
(2p + 3d, m=0)/√2	Balmer-α	2.19 fs	656.3 nm (red)

The panel shows each state's energy in eV, the oscillation period, the emitted wavelength, how much real time one second of animation stands for, and a live plot of the electron's average position ⟨x⟩ and ⟨z⟩, which is its electric dipole moment.

How to read it
Color shows the phase of ψ. Lobes that have opposite colors have opposite signs.
Point density is the probability density. Brightness carries no extra meaning.
The white dot is the nucleus. It is drawn as a point because at true size (a proton radius of about 0.84 fm, roughly 1/63,000 of a Bohr radius) it would be invisible.
The faint ring has a radius of 5 a₀ (about 0.26 nm), for scale. The vertical line is the z axis.
The highlighted trails follow 160 of the particles.
Physics
Atomic units throughout: ħ = mₑ = e = a₀ = 1, with energies Eₙ = −1/(2n²) Hartree.
The wavefunctions are the exact normalized hydrogen eigenfunctions ψₙₗₘ = Rₙₗ(r) Yₗₘ(θ, φ), written in Cartesian form as C · P(x, y, z) · e^(−r/n). Here P is a solid-harmonic polynomial.
Time evolution is exact: ψ(x, t) = Σ cₖ ψₖ(x) e^(−iEₖt).
Sampling: for the n = l + 1 states used here, the radial distribution is a Gamma(2l + 3, n/2) variate and the angular part uses rejection sampling. Superpositions are sampled from the mixture Σ|cₖ|²|ψₖ|² and accepted with probability |ψ|² / (K · mixture). This is exact.
Motion: v = Im(ψ* ∇ψ) / |ψ|², which is the probability current divided by the density. Gradients are computed analytically. Positions are integrated with an adaptive midpoint (RK2) step, and speed is capped near nodes, where it formally diverges.
Checks: the sampled mean radii match the theoretical ⟨r⟩ = [3n² − l(l+1)]/2 (1.5, 5 and 10.5 a₀). The evolved centroid of (1s + 2p₀)/√2 swings between +0.745 and −0.745 a₀, which matches ⟨1s|z|2p₀⟩ = 128√2/243.
Limitations
Non-relativistic. There is no spin, fine structure or Lamb shift, so states with the same n are treated as having exactly the same energy.
The superpositions are idealized: they do not decay. A real excited 2p state emits its photon in about 1.6 ns, which is millions of oscillation periods.
The particle paths are one interpretation of quantum mechanics (de Broglie–Bohm). The density they trace out is the same in every interpretation. The paths themselves are not observable.
Only n = l + 1 states are included (no radial nodes). Adding 2s, 3s or 3p would need the general radial functions.
