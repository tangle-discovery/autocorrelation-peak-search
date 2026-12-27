# Methods and scoring replica

Score (frozen verifier replica, board.json verifier sha256 b8288d59..., reproduces the
published score 1.449109789331911 to all printed digits):

    n = len(values); dx = 0.5/n
    C = abs(max(convolve(f, f) * dx)) / (sum(f) * dx)**2   [numpy.convolve]

Scale-invariant; normalize sum(f)*dx = 1, then C = max_k A_k with
A_k = dx*conv(f,f)_k over all 2n-1 shifts. Mean of A_k over shifts is then
2n/(2n-1) ~ 1, so C >= 131072/131071 (about 1.000008) on this grid; published best 1.4491 sits
far above it with a nearly flat peak (55,158 shifts within 1e-8 of the
max, t in ~[-0.48, 0.35]) and deep negative lobes elsewhere (unpenalized: only the
positive max counts).

## Polynomial formulation and numerical searches

- Polynomial view: the discrete problem is exactly "choose a real polynomial P of
  degree n-1 (its coefficients are the values) and minimize 131072 * max_k
  (P^2)_k / P(1)^2" — the score is the largest coefficient of the square of P
  against the squared value at 1. The exact floor 131072/131071 corresponds to P^2 having all
  coefficients equal, which is impossible (the z-transform of a flat coefficient
  list has simple roots, a square needs double roots), so the floor is not
  attainable; how close a square can get to flat is the whole problem.
- First-order optimality of the published vector: a FISTA dual certificate over the
  57,914 shifts within 1e-7 of the max finds a nonnegative multiplier combination
  with ||sum lambda_k g_k|| ~ 6e-6 against individual gradient norms ~0.05 — the
  published point is stationary to about 1e-4 relative, which suggests but does not establish first-order stationarity (an LP over the 2,000 shifts within 1e-9 of the normalized peak was set up and
  its dual solved instead; the primal LP in 65,536 variables was too slow).
- A Gauss-Newton attempt to drive the whole 58k-shift plateau below C - 1e-3 by
  FFT-based least squares failed: residual 0.238, no line-search gain.
- Optimizer rebuilt: smoothed-max Adam with beta annealed 1 -> 1e4 (opt.py), plus
  an exact active-set Newton polisher (newton2.py) that solves, by LSQR with FFT
  matvecs, for a move pushing every shift within a margin of the max down by delta
  and line-searches the exact score.
- Reported multistart landscape: random low-frequency, blocky, steep-edge and dithered
  starts converge to 2.0-2.7 (the uniform-box attractor is C=2); published + noise
  converges to ~1.4509 and then, under Newton, down to ~1.44911; the mirrored
  published converges back to exactly 1.449109789. The published basin dominates:
  every entry into it lands above the record and descends toward it, never below.
- Comb fixed points: distinct near-published solutions polish to distinct fixed
  points — 1.449110186, 1.449110227, 1.44983... — a family of "combs" (plateau
  with dips) whose values lie within ~1e-6 above the record. The arena's top two
  entries (1.44912195 and 1.449109789) are two such combs. Beating the record by
  the required 1e-5 needs a comb structurally better than this whole family, not a
  finer polish: polishing precision is already ~1e-12 while the family sits ~1e-6
  above the record.
- Spike (Sidon-set) constructions: m equal spikes with all pair-sums distinct give
  C = 262144/m^2, but Sidon sets in 65,536 slots cap at m ~ 362, so C >= 2 — worse
  than the published best. Blending two unrelated solutions fails because the
  cross-convolution term has mean 1 and peaks near the same level.

Programs used in the search, not included here: score replica,
opt.py, polish.py, newton2.py, dual.py, lpdesc.py, gnpush.py.
