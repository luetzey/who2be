- The web toolchain now resolves `tar` 8.1.4 (override), `cross-spawn` 7.1.2,
  `glob` 14.0.8 and `minimatch` 11.0.10 (overrides raised), closing the OSV
  findings published between 2026-12-01 and 2026-12-05 for these packages:
  17 `tar` advisories (e.g. GHSA-ph3c-p786-j4rp, GHSA-7c32-79xj-j3jp),
  GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f
  (`cross-spawn`), GHSA-c6wh-w8c3-cv3g and GHSA-qxr8-q827-836c (`glob`),
  GHSA-c859-jr93-m5j4 and GHSA-cf2h-pxjq-68xw (`minimatch`). `tar` is only
  pulled in by `node-gyp` and `pacote` below the CI license gate
  (`license-checker-rseidelsohn`); no upstream release accepts `tar` 8 yet.
  All four packages are dev-only tooling and not part of the shipped web
  bundle.
