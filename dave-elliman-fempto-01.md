

Most of Dave Elliman's headline "cosmic numbers" sit 10 to 40 orders of magnitude away from our 1–10 fm window (10–100 nodes at 0.1 fm/node, or \hbar c / r \approx 20\text{–}200\text{ MeV})—but the physical anchors holding up his gravity, cosmology, and baryon chains land squarely inside it.
Scale Filter: Which of Dave's Cosmic Numbers Live in 1–10 fm?
| Dave's Cosmic / Particle Number | Physical Length Scale (\hbar c / E or r) | In 1–10 fm? |
|---|---|---|
| LHAASO Crab electrons (2.3 PeV) / GRB dispersion (E_QG,2) | < 4.7 \times 10^{-17}\text{ fm} to 5.3 \times 10^{-12}\text{ fm} | No — 12–17 orders below |
| Electroweak m_W (80.37 GeV) / Higgs VEV (246 GeV) | \sim 0.0008\text{–}0.0025\text{ fm} | No — sub-grid |
| \Lambda_{\text{QCD}} gravity bridge anchor & string breaking | 0.6–1.25 fm (6–13 nodes) | Yes |
| Proton anchor & BBN deuterium bottleneck (r_p, r_d, \Delta_D) | 0.84–2.13 fm (8–22 nodes) | Yes |
| Cherenkov electron wavelength at 14–45 MeV (a = 0.1–1 fm) | 4.4–14 fm (44–140 nodes) | Yes (lower edge) |
| Neutrino mass scale (m_\nu \sim 0.05\text{ eV}, \sum m_\nu \approx 58.8\text{ meV}) | \sim 3.95\,\mu\text{m} (4 \times 10^9\text{ fm}) | No — macroscopic |
| Hubble horizon R_{dS}, \Omega_\Lambda, KiDS-1000 lensing | 10^{21}\text{–}10^{41}\text{ fm} | No — cosmological |
Because moore26's 32^3 (3.2 fm) and 64^3 (6.4 fm) boxes sit right on top of the hadronic-to-nuclear transition, the cleanest way to test these anchors without arbitrary unit fitting is through dimensionless ratios (matching Dave's own From Counts to Observables discipline). Five concrete 1–10 fm tests drop straight out of the overlap.
Five Concrete 1–10 fm Tests for moore26
1. QCD String-Breaking Distance & Thermal Deconfinement (1.1–1.3 fm / 11–13 nodes)
Dave's gravity normalization (M_P^2 = (\alpha_0/C_{\text{loop}})\Lambda_{\text{QCD}}^3 R_{dS}) is anchored at the QCD confinement scale (\Lambda_{\text{QCD}} \approx 332\text{ MeV}, or \hbar c / 200\text{ MeV} \approx 0.99\text{ fm}), and his From Counts to Observables strong-sector gate explicitly calls for extracting the static potential V(R) \to \sigma and the dimensionless ratio T_c / \sqrt{\sigma}.
 * Current physical benchmarks (2025–2026 lattice QCD): Dynamical 2+1-flavor lattice QCD places static-quark string breaking at l_c \approx 1.14\text{–}1.22\text{ fm}—which at 0.1 fm/node is literally 11–12 nodes, right on top of moore26's Phase 7 string-break gate (>= 12 nodes). The QCD crossover temperature is T_c = 156.5(1.5)\text{ MeV} (\hbar c / T_c \approx 1.26\text{ fm}), with pure-gauge continuum ratio T_c / \sqrt{\sigma} = 0.629(3).
 * The moore26 test: Measure two dimensionless ratios instead of relying on the hardcoded 12-node threshold:
   * Check whether moore26's energetic break point obeys r_{\text{break}} \approx 2 E_{\text{endpoint}} / \sigma_{\text{tube}} (using qString / qTubeToll tension vs. pair-produced endpoint mass).
   * Heat a static flux tube in a qBathEq / qVacSpec bath to find the melting temperature T_{\text{melt}} where string tension drops to zero, and compute the dimensionless ratio T_{\text{melt}} / \sqrt{\sigma_{\text{tube}}}.
2. The BBN "Deuterium Bottleneck" & Photo-Dissociation Curve (0.84–2.13 fm / 8–22 nodes)
Dave cites Big Bang Nucleosynthesis (BBN) alongside the CMB as the empirical anchor for \eta = n_B / n_\gamma (PDG 2025 puts BBN-only at \eta_{10} = 6.040 \pm 0.118, CMB+BBN at 6.115 \pm 0.038, and primordial \text{D/H} = (2.508 \pm 0.029) \times 10^{-5}). What actually controls BBN is a pure 1–10 fm nuclear-thermodynamics gate:
 * Current physical benchmarks: The CODATA 2022 rms charge radii are r_p = 0.84075(64)\text{ fm} (~8.4 nodes) and r_d = 2.12778(27)\text{ fm} (~21.3 nodes), giving a dimensionless size ratio r_d / r_p = 2.531. Because the photon-to-baryon ratio is so huge (\eta^{-1} \sim 1.6 \times 10^9), high-energy tail photons continuously photo-dissociate deuterium (\Delta_D = 2.23\text{ MeV}) until the bath cools to T \simeq 0.1\text{ MeV}—about 22× colder than the binding energy itself.
 * The moore26 test (plugs straight into Campaign 7 Stage 2): Once two moving knots fuse into a retained dimer with measurable binding defect \Delta E_{\text{bind}} = E_{\text{rest}}(A) + E_{\text{rest}}(B) - E_{\text{rest}}(AB):
   * Measure the dimer-to-monomer RMS radius ratio r_{\text{dimer}} / r_{\text{monomer}} against 2.53.
   * Immerse the bound dimer in a thermal photon bath (qVacSpec geometric/Planck spectrum + qModeLedger) and sweep bath temperature T_{\text{bath}} at high photon-to-dimer density to measure the photo-dissociation threshold T_{\text{diss}} / \Delta E_{\text{bind}}. Seeing the high-\nu tail of qVacSpec break dimers well below T_{\text{bath}} = \Delta E_{\text{bind}} is a direct, local-ledger analog of the BBN deuterium bottleneck.
3. The Nuclear Force Profile & Coulomb Barrier (0.5–4.0 fm / 5–40 nodes)
Across his particle primers, Dave emphasizes that nuclear stability (why bound neutrons outlive free neutrons and why heavy nuclei need extra neutrons) is a three-zone balance across 0.5–4 fm: short-range Pauli exclusion, intermediate nuclear attraction (pion range \hbar c / m_\pi \approx 1.41\text{ fm}), and long-range 1/r^2 Coulomb repulsion.
 * The moore26 test: Map the static two-knot interaction force F(r) from r = 4 to 30 nodes (0.4–3.0 fm) with all three existing moore26 sectors active together:
   * Core (< 8 nodes / < 0.8 fm): qParCore / qChargeCore volumetric exclusion.
   * Well (8–18 nodes / 0.8–1.8 fm): qSpinCouple / qDescForce + qTubeToll conduit attraction.
   * Tail (> 18 nodes / > 1.8 fm): qMaxwell Coulomb repulsion (already verified to 0.2% of Q/(4\pi r^2) at r = 11).
 * Extracting the Coulomb barrier peak (radius r_{\text{barrier}} and height V_{\text{barrier}} relative to the well depth V_{\text{well}}) gives a clean dimensionless nuclear-fusion benchmark on a 64^3 grid (6.4 fm).
4. The Cherenkov Wake & Subluminal/Superluminal Drag Threshold (1–6 fm / 10–60 nodes)
Dave's gravity_fermions_lattice §8.5 bound showed that a 0.1 fm crystal hits vacuum Cherenkov emission at 45 MeV (\lambda \approx 4.4\text{ fm}, 44 nodes) and a 1 fm crystal hits it at 14 MeV (\lambda \approx 14\text{ fm}). Even with 0.1 fm treated strictly as a coarse-grained nuclear simulation grid, moore26 actually contains an executable laboratory for this exact physics.
 * The moore26 test: In qMaxwell, default 2-substep Yee propagation has c_{\text{EM}} = 1.0\text{ cell/tick}, while FCC diagonal matter hops can reach v \le \sqrt{2} \approx 1.414\text{ cells/tick}; setting bit 9 (0x200) switches to 3 substeps with c_{\text{EM}} = 1.5 > \sqrt{2}. Launching a charged walker across 10–60 nodes (1–6 fm) and sweeping \vert{}p\vert{}/m across v = 1.0 under 2-substep vs. 3-substep directly measures the onset of Cherenkov radiation drag (energy exported into maxE/maxB waves vs. kinetic momentum loss) when a particle outruns its own gauge field—a live dynamical realization of the exact mechanism behind Dave's LHAASO threshold.
5. Baryon-vs-Meson Binding & Hyperfine Splitting Ratio (1–2 fm / 10–20 nodes)
In ledgers_stacks_and_cells §9 Step 7, Dave tracks the dimensionless hadron mass-splitting ratio (\Delta - N) / (\rho - \pi) (3/4 from equal-strength static spin coupling vs. 0.46 measured) and the fact that each quark pair in a baryon binds half as strongly as the pair in a meson.
 * The moore26 test: Using qDescForce (which already produces the exact 3:1 singlet -12 vs. triplet +4 Heisenberg contraction) and qEnergyMass = 1 (which converts shed conduit winding into real E_{\text{rest}} mass defect), compare the stabilized rest-energy splittings of:
   * 2-knot dimer (antiparallel singlet vs. parallel triplet), and
   * 3-knot triad (mixed-spin nucleon analog vs. all-parallel \Delta analog).
 * Measuring the ratio (E_{\text{triad},\parallel} - E_{\text{triad},\text{mixed}}) / (E_{\text{dimer},\parallel} - E_{\text{dimer},\text{anti}}) after radiative \gamma export tests whether a 1–2 fm topological substrate reproduces the 0.46–0.75 band naturally.
Out of these five, Test 2 (the BBN deuterium-bottleneck photo-dissociation curve) and Test 3 (the 0.5–4 fm nuclear Coulomb barrier) align almost 1-for-1 with Campaign 7 Stage 2, while Test 4 (the c_EM = 1.0 vs. 1.5 Cherenkov wake sweep) can be run right now on our current moore26.c binary without changing a single line of C. Which one looks most interesting to spec out first?

