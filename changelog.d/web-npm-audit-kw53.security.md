- Web dev tooling picks up the December advisories: `vite` 8.4.6
  (GHSA-p4f5-76q4-ffq7, dev-server RCE), `cross-spawn` 7.1.2 via override,
  `glob` 14.0.9 and `minimatch` 11.0.28 (raised override floors),
  `http-cache-semantics` 4.3.0, `postcss-selector-parser` 7.2.1, `parse5`
  8.1.1 and `semver` 6.3.2 / 7.8.6. `tar` 7.5.21 stays with 19 time-boxed
  OSV exceptions until 2027-01-31: it only enters through
  `license-checker-rseidelsohn` (pacote, node-gyp), is not in the production
  image, and every fix lives in tar 8, which pacote cannot run yet.
