# CLAUDE.md

## What this is
CPL-Sync (Fan, Wang, Rubenstein, Murphey, IROS 2019): certifiably correct planar pose-graph optimization
(SE(2) synchronization) using the complex-number representation. The rotations are unit complex numbers,
the SDP relaxation is over n x n complex Hermitian matrices, solved with a Riemannian staircase (RTR on a
product of complex oblique manifolds), then rounded; global optimality is certified by the minimum
eigenvalue of the certificate matrix S - Lambda(Y) (Lanczos via Spectra). The repo also bundles SE-Sync
(Rosen et al.) for comparison.

## Layout
- `C++/CMakeLists.txt` top-level project: builds `libSESync`, `libCPLSync`, `libOptimization` and the driver `CPL-Sync`.
- `C++/CPL-Sync/{include,src}`: `CPLSync.cpp` (staircase driver, verbose output), `CPLSyncProblem.cpp` (objective,
  gradient, Hessian, preconditioners, Lambda), `Oblique.cpp` (manifold), `CPLSync_utils.cpp` (g2o reader, chordal init).
- `C++/SE-Sync/`: SE-Sync library. `C++/Optimization/`: Rosen's TNT/RTR solver (header-only). `C++/Spectra/`: eigen solver.
- `C++/Eigen/`: vendored Eigen 3.3.7 with a modified `CholmodSupport.h` (README: must use it).
- `C++/examples/cpl_sync.cpp`: `CPL-Sync <file.g2o> [CPL|SE] [out_poses.txt]`.
- `data/2D/*.g2o` (16 planar datasets, paper Table I), `data/3D/*.g2o` (not used by CPL-Sync, which is planar only).

## Build
Needs SuiteSparse (CHOLMOD/SPQR), BLAS/LAPACK, CMake >= 3.1, C++14. Out-of-source:
`mkdir build && cd build && cmake ../C++ -DCMAKE_BUILD_TYPE=Release && make CPL-Sync`. Uses `-march=native`.

## Run
`build/bin/CPL-Sync data/2D/intel.g2o CPL` (or `SE`). Default ranks r0 = 2 (CPL) / 3 (SE), as in the paper.
The verbose output reports F(Y), tr(Lambda), the SDP duality gap, lambda_min(S - Lambda), F(x), the
suboptimality bound and the total time with / without the eigenvalue check (the paper's "total time"
corresponds to the time *without* the check).

## Notes
- `read_g2o_file` treats a blank line as a repeat of the previous token, so a trailing blank line re-adds the last edge
  (kitti_00/02/05/06/07/09, manhattan); harmless for the results (f* matches the paper).
- kitti_08.g2o contains odometry edges only (a tree): f* = 0, trivially certified; it is not in the paper table.

## Docker (replication)
- `Dockerfile` (Ubuntu 18.04, apt SuiteSparse, Release build) and `docker/run_demo.sh` + `docker/summarize.py`.
- `docker build --progress=plain -t osrr/fantaosha__cpl-sync:demo .`
- `docker run --rm --name osrr_cplsync osrr/fantaosha__cpl-sync:demo` runs CPL-Sync and SE-Sync on all 16 2D datasets
  (~1 min), prints a table vs the paper's Table I and `[demo] RESULT: PASS` if every CPL-Sync run is certified.
- Env vars: `DATASETS`, `ALGS` ("CPL SE"), `TIMEOUT` (s per run). CPU-only; no GPU used.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/fantaosha__cpl-sync:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/fantaosha__cpl-sync:demo osrr/fantaosha__cpl-sync:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
