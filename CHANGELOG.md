# Changelog

All notable changes to this project are documented here. It is generated from
[Conventional Commits](https://www.conventionalcommits.org) by
[git-cliff](https://git-cliff.org) — do not edit it by hand.

## [0.4.11](https://github.com/sorinirimies/tui-slider/compare/v0.4.10...v0.4.11) — 2026-12-17

### 📦 Dependencies

- Nightly cargo update 2026-12-16 ([`1bab8dc`](https://github.com/sorinirimies/tui-slider/commit/1bab8dc91dc706b8677101b6571b7303ebdb7945))
- Nightly cargo update 2026-12-14 ([`e85d879`](https://github.com/sorinirimies/tui-slider/commit/e85d8790b68d214db65a786e2d7db77b07196fd4))
- Nightly cargo update 2026-12-11 ([`7b88e29`](https://github.com/sorinirimies/tui-slider/commit/7b88e29a1210daece66117a3f888a5fc648df5ef))

### 🔧 Chores

- **license:** Dual license under MIT OR Apache-2.0 ([`8d1bc85`](https://github.com/sorinirimies/tui-slider/commit/8d1bc8584482b7da46b4f3e9f10d79322aaba8ec))

## [0.4.10](https://github.com/sorinirimies/tui-slider/compare/v0.4.9...v0.4.10) — 2026-12-10

### 📦 Dependencies

- Upgrade dependencies 2026-12-10 ([`8c805d8`](https://github.com/sorinirimies/tui-slider/commit/8c805d863662c18c7be9168ae49a9fa7024170f7))
- Nightly cargo update 2026-12-05 ([`e191dee`](https://github.com/sorinirimies/tui-slider/commit/e191dee94cc1d6804b1d2a19624545342d108ea9))
- Nightly cargo update 2026-12-04 ([`2c69c88`](https://github.com/sorinirimies/tui-slider/commit/2c69c8886a9342b8c1a3d6f7a31a2b00458c687a))
- Nightly cargo update 2026-12-02 ([`a44544e`](https://github.com/sorinirimies/tui-slider/commit/a44544ef4861cd1a6d5142d8baf7bceb80798a6e))
- Nightly cargo update 2026-12-01 ([`86c68a6`](https://github.com/sorinirimies/tui-slider/commit/86c68a6d1fc0d6731dcc9aa97cdbef389d32651c))
- Nightly cargo update 2026-11-27 ([`dfe4abb`](https://github.com/sorinirimies/tui-slider/commit/dfe4abb3d06b793858a50568fe0f4ba37d6a09be))
- Nightly cargo update 2026-11-26 ([`f9ec436`](https://github.com/sorinirimies/tui-slider/commit/f9ec43633b23f89204ed4c5b576ee54b1d74a5c8))

### 🔄 CI and release

- Fix workflow parity tests for the Codeberg mirror; deps: serde_json 1.0.157 ([`fef23ea`](https://github.com/sorinirimies/tui-slider/commit/fef23ea9428a2cfd4e5204267c7118bb0770bb16))
- Skip the Git LFS pre-push check when mirroring to Codeberg ([`b53f356`](https://github.com/sorinirimies/tui-slider/commit/b53f35653b2f3326910f673e5af0159ccef6deac))
- Mirror the default branch and tags to Codeberg ([`b6bd1dc`](https://github.com/sorinirimies/tui-slider/commit/b6bd1dcd9b5e8e327ae7e0bb2efa22b08402c997))
- Run macOS nightly in macos.yml, not on every push ([`90ec2bc`](https://github.com/sorinirimies/tui-slider/commit/90ec2bc2830f3c6b1ae2cf9e911ed919f465a919))

## [0.4.9](https://github.com/sorinirimies/tui-slider/compare/v0.4.8...v0.4.9) — 2026-11-25

### 📦 Dependencies

- Upgrade dependencies 2026-11-25 ([`29c4e3a`](https://github.com/sorinirimies/tui-slider/commit/29c4e3a06e4f0074239eec7277a7da84361f0b9f))
- Nightly cargo update 2026-11-24 ([`fdc5a93`](https://github.com/sorinirimies/tui-slider/commit/fdc5a935f9567baaa8a843a90058dbab1b8f0312))
- Nightly cargo update 2026-11-18 ([`2468bee`](https://github.com/sorinirimies/tui-slider/commit/2468bee29f89c779f23f44a30756c03739e09319))
- Nightly cargo update 2026-11-17 ([`90d3e3b`](https://github.com/sorinirimies/tui-slider/commit/90d3e3b9ba69c12befeb09d5e92d41fe0955d768))
- Nightly cargo update 2026-11-14 ([`9feb8fe`](https://github.com/sorinirimies/tui-slider/commit/9feb8fe2db38c6d65e79f6a6d0aafade1bfa0286))
- Nightly cargo update 2026-11-13 ([`8bb1738`](https://github.com/sorinirimies/tui-slider/commit/8bb1738c31032c1d8e58933d647cbf6715e405b1))
- Nightly cargo update 2026-11-12 ([`1817969`](https://github.com/sorinirimies/tui-slider/commit/181796945459a9dcf7567d0de4471d0772f0f73c))

### 🔄 CI and release

- Move the nightly failure notice into scripts/ci/notify_failure.nu ([`598ec3b`](https://github.com/sorinirimies/tui-slider/commit/598ec3b9898c9a6d1c970455715467c9f8ab29d7))
- Open an issue when the nightly fails; fix header comment ([`5331a9f`](https://github.com/sorinirimies/tui-slider/commit/5331a9f3c7f3328940bec4cb8fa20971cf8ca071))

## [0.4.8](https://github.com/sorinirimies/tui-slider/compare/v0.4.7...v0.4.8) — 2026-11-11

### ♻️ Refactor

- Remove dead_code allows the build doesn't need; gate on unused dependencies ([`5f3ca4c`](https://github.com/sorinirimies/tui-slider/commit/5f3ca4c59f19783ff6461409b9ecd86d266c6399))

### 📚 Documentation

- Drop the per-repo agent rules skill; the shared skills cover it ([`9b4d875`](https://github.com/sorinirimies/tui-slider/commit/9b4d875771bd82088f8f8617465c89e78cbfb952))
- This repo's agent rules as a project skill in .agents/skills ([`84f7c52`](https://github.com/sorinirimies/tui-slider/commit/84f7c5220b6f5b54932666ae33e9c3307fe71d8e))
- **readme:** Add the Audit and Fuzz badges ([`e2ec285`](https://github.com/sorinirimies/tui-slider/commit/e2ec285c94a6a86c44192f9d33e1e724e2239fac))
- Move agent rules from .zed/rules.md to AGENTS.md ([`3963c3d`](https://github.com/sorinirimies/tui-slider/commit/3963c3d88a8976d4fe6a130661e4c0f43edbeabf))

### 📦 Dependencies

- Upgrade dependencies 2026-11-11 ([`697cefd`](https://github.com/sorinirimies/tui-slider/commit/697cefd98e1c878bcf562488e6cf7d50137fd0cc))
- Nightly cargo update 2026-11-10 ([`a140c96`](https://github.com/sorinirimies/tui-slider/commit/a140c96bd9ac910b04f53598ad8c28960f27afec))
- Nightly cargo update 2026-11-09 ([`4dcdd5e`](https://github.com/sorinirimies/tui-slider/commit/4dcdd5eec1638e7e07b273b6e98fbfba7926cdff))
- Nightly cargo update 2026-11-07 ([`7a326e1`](https://github.com/sorinirimies/tui-slider/commit/7a326e105f2d48126d6b6e672d13181af141b823))
- Nightly cargo update 2026-11-06 ([`3bf27be`](https://github.com/sorinirimies/tui-slider/commit/3bf27beb2f9f0a36b588ba91767df35d271fc0ae))
- Nightly cargo update 2026-11-05 ([`6b1f3a0`](https://github.com/sorinirimies/tui-slider/commit/6b1f3a05a0efa2c0f193bfa93a96e22d308c7c80))
- Nightly cargo update 2026-11-03 ([`492f180`](https://github.com/sorinirimies/tui-slider/commit/492f180057987a80e4a84738c76598bbcb983c63))
- Update Cargo.lock ([`822c858`](https://github.com/sorinirimies/tui-slider/commit/822c858b6dc6d6fe6b8fdb3f1b779e94ae11a864))
- Update Cargo.lock ([`f9d9753`](https://github.com/sorinirimies/tui-slider/commit/f9d9753c67584a2acfdd7e8fda255d87dbc32a7e))
- Update Cargo.lock ([`7f43e28`](https://github.com/sorinirimies/tui-slider/commit/7f43e28113f90a330d88d06f9e8976bcd03d8d5b))

### 📦 Build

- Align tooling with the library template ([`83d566e`](https://github.com/sorinirimies/tui-slider/commit/83d566e379a2ea1b3b17adea9a7356c3370c5610))

### 🔄 CI and release

- **release:** Run the release from the triggering ref so a manual dispatch works for tags older than the scripts ([`414b47c`](https://github.com/sorinirimies/tui-slider/commit/414b47cdd4985142dbccbecff08135caef14029d))
- **gitea:** Check the MSRV on Gitea too, with the same command as GitHub ([`22bd682`](https://github.com/sorinirimies/tui-slider/commit/22bd68223c40d48a41cdd2e7e59b76f6fe1d979c))
- Download archives to a file so curl retries a dropped transfer, instead of piping into tar ([`f009d12`](https://github.com/sorinirimies/tui-slider/commit/f009d124138d54026100721d0980bfa05a98c609))
- The Dependabot sweep asks for a rebase on conflicts and keeps going after a failed merge ([`3a10c10`](https://github.com/sorinirimies/tui-slider/commit/3a10c104564fe1c6891994a0722ee53903c55778))
- Bump softprops/action-gh-release from 2 to 3 (#8) ([`0090073`](https://github.com/sorinirimies/tui-slider/commit/0090073b6443eb9ac644d1a8d9f75c8860b41537))
- Merge green Dependabot PRs, majors included, with a nightly sweep; nightly commits skip ignored lockfiles ([`196ff2e`](https://github.com/sorinirimies/tui-slider/commit/196ff2e1018c60d91c01fc53e262adf21f121fc2))
- Scan the git history for secrets with gitleaks ([`a30ef49`](https://github.com/sorinirimies/tui-slider/commit/a30ef4972f69dd7ea2b121cf7649ebc81d7c6cb3))

### 🔧 Chores

- Remove AGENTS.md ([`73f0f3f`](https://github.com/sorinirimies/tui-slider/commit/73f0f3f28b16111169673629e5d4c7d96141ac28))

## [0.4.7](https://github.com/sorinirimies/tui-slider/compare/v0.4.6...v0.4.7) — 2026-10-28

### 📦 Dependencies

- Update Cargo.lock ([`86bb944`](https://github.com/sorinirimies/tui-slider/commit/86bb9445dfa08f659b4a794f07c5e4fa80707f00))
- Update Cargo.lock ([`86361a5`](https://github.com/sorinirimies/tui-slider/commit/86361a55b9b88133770b8bb36f27ba7621dcaf16))
- Bump tui-nuances to 0.1.10 ([`c2b06f4`](https://github.com/sorinirimies/tui-slider/commit/c2b06f441dfa7d8221d48119aa08a04bb1ec0d53))

## [0.4.5](https://github.com/sorinirimies/tui-slider/compare/v0.4.4...v0.4.5) — 2026-10-26

### ✨ Features

- Enable the tui-nuances theme feature by default ([`2bc9892`](https://github.com/sorinirimies/tui-slider/commit/2bc989227fe76a611d9db69173a062e62e390514))
- **theme:** SliderStyle::theme keeps explicitly set colors in either call order ([`c25ec99`](https://github.com/sorinirimies/tui-slider/commit/c25ec9991b6140ee1034acd0ce4274b13e4d235c))
- **theme:** Focus-aware theming via Slider::focused; theme-driven focus border in example ([`f0f687f`](https://github.com/sorinirimies/tui-slider/commit/f0f687f27a96b8d72398eedb264fa617e6a7e411))
- **theme:** Re-export ThemeSwitcher; use it and terminal downgrade in comprehensive example ([`734024b`](https://github.com/sorinirimies/tui-slider/commit/734024b9259673fb77016d6068093a60578756c7))

### 🐛 Bug fixes

- Avoid NaN in set_percentage for overflowing ranges (fuzz crash) ([`69cb06a`](https://github.com/sorinirimies/tui-slider/commit/69cb06acb0d2deefd08493b0356fc605641985a1))

### 📚 Documentation

- **vhs:** Comprehensive tape cycles themes with theme-driven focus border ([`93e552b`](https://github.com/sorinirimies/tui-slider/commit/93e552b04a145f2b76417149e8fa8201deca697b))

### 📦 Dependencies

- Update Cargo.lock ([`1e254b3`](https://github.com/sorinirimies/tui-slider/commit/1e254b3b5c482d2af5a3b0778e422f6ca943249b))
- Update Cargo.lock (#2) ([`659c705`](https://github.com/sorinirimies/tui-slider/commit/659c70577fa6622b7e5f695e6c90236c6cd41019))

### 🔄 CI and release

- Bump actions/checkout from 4 to 7 (#3) ([`29ebcd0`](https://github.com/sorinirimies/tui-slider/commit/29ebcd0e58d729d5264e053dfd82cf27387660a8))
- Bump softprops/action-gh-release from 2 to 3 (#6) ([`0767604`](https://github.com/sorinirimies/tui-slider/commit/0767604b707cebe41a2d41e22eb1e3c56a52dfff))
- Bump clechasseur/rs-clippy-check from 4 to 5 (#5) ([`203ad0f`](https://github.com/sorinirimies/tui-slider/commit/203ad0fb9685f1a0a1b1663e380528ebbdbe7aca))
- **gitea:** Nightly workflow-action bumps ([`15580e9`](https://github.com/sorinirimies/tui-slider/commit/15580e99a40713d3f916e86c6502ffe0af236f1c))
- Automerge major dependabot bumps too ([`e385a85`](https://github.com/sorinirimies/tui-slider/commit/e385a8588592614bf677efe1d46eb02e4bf2f360))
- Automerge green PRs (workflow_run) + dependabot for actions ([`01dd8fc`](https://github.com/sorinirimies/tui-slider/commit/01dd8fc57086cdcb31a5097a87f94aa14bd24d86))
- Run clippy directly (rs-clippy-check needs api.github.com) ([`7be0acd`](https://github.com/sorinirimies/tui-slider/commit/7be0acd92bdd5fba0bdc6940e65b9cdf2ec1526d))
- Stop calling api.github.com (runner can't resolve it); pin/derive Nushell via github.com ([`f6187c3`](https://github.com/sorinirimies/tui-slider/commit/f6187c3d00801dd72c54ddde58cdf5f190ba3814))
- Nightly update pushes to main directly like tui-spinner (no manual-merge PR) ([`b92ee12`](https://github.com/sorinirimies/tui-slider/commit/b92ee12e3d1c16365c9a7fcad4f2628ddebab082))

### 🔧 Chores

- Drop unused import ([`f2cd7d9`](https://github.com/sorinirimies/tui-slider/commit/f2cd7d98adeb3058de2b18f985bcaccc9ac0f197))
- Update fuzz lockfile dependencies ([`995addd`](https://github.com/sorinirimies/tui-slider/commit/995addd597ea08f0aa1182ce8830d2b89d4f689a))
- Bump tui-nuances to 0.1.7 ([`4be1750`](https://github.com/sorinirimies/tui-slider/commit/4be1750fb8d6a050280a7760a438294ef39a766f))

## [0.4.4](https://github.com/sorinirimies/tui-slider/compare/v0.4.3...v0.4.4) — 2026-10-18

### 🔄 CI and release

- **gitea:** Close stale nightly update PR when nothing to update ([`4ce5ac3`](https://github.com/sorinirimies/tui-slider/commit/4ce5ac3fafd06c85d6cde77732113dac66bb6245))

## [0.4.3](https://github.com/sorinirimies/tui-slider/compare/v0.4.2...v0.4.3) — 2026-10-18

### ✨ Features

- Crossterm event helpers; fix percentage for tiny/overflowing ranges ([`b383c53`](https://github.com/sorinirimies/tui-slider/commit/b383c534a69a21416fdc6ca077d0fd2aef980527))
- **state:** Vertical cell mapping, fix step float drift; chore(deps): update Cargo.lock ([`66947d4`](https://github.com/sorinirimies/tui-slider/commit/66947d412eba4f8ab07ee2cff8af5f7c041a747f))

### 🐛 Bug fixes

- **vertical:** Center label/value on the bar, not the area ([`84b6df7`](https://github.com/sorinirimies/tui-slider/commit/84b6df71aada89b6100b580b171b280e57f0ec9d))
- **scripts:** Bump_version.nu rejects versions lower than current ([`bb9a0e4`](https://github.com/sorinirimies/tui-slider/commit/bb9a0e4cd47299c1a0134cfff5077539e81b3a08))

### 📚 Documentation

- **examples:** Rewrite comprehensive demo as a studio mixer ([`84af46d`](https://github.com/sorinirimies/tui-slider/commit/84af46ddab5d8675f3f6fe8a2008f7a059de71a2))
- Regenerate demo GIFs, refresh README ([`060d669`](https://github.com/sorinirimies/tui-slider/commit/060d6693c9d95563eff6340b83ad8272832a649f))

### 🔄 CI and release

- **gitea:** Install nushell from release tarball (setup-nu needs Node 20) ([`f34309e`](https://github.com/sorinirimies/tui-slider/commit/f34309e7a9891cd1d2f7cc7f29dfa98dab0dcd00))

## [0.4.2](https://github.com/sorinirimies/tui-slider/compare/v0.4.1...v0.4.2) — 2026-10-18

### ✨ Features

- **state:** Add set_from_cell/cell matching rendered handle position ([`946c1ea`](https://github.com/sorinirimies/tui-slider/commit/946c1eadec95b1a8922e7ad7b8fbcee043b127a8))

### 📚 Documentation

- **readme:** Document set_from_cell/cell for mouse input ([`06afb4a`](https://github.com/sorinirimies/tui-slider/commit/06afb4a5851129d7241100cf56d12b2f6999a9c1))

### 🔧 Chores

- **fuzz:** Track Cargo.lock and ignore fuzz build/corpus output ([`0cdc41a`](https://github.com/sorinirimies/tui-slider/commit/0cdc41ab475a84edae01e7f8a7b4d3b2b06d8ce4))

## [0.4.1](https://github.com/sorinirimies/tui-slider/compare/v0.4.0...v0.4.1) — 2026-10-18

### 🐛 Bug fixes

- Align horizontal bar fill with handle position (fixes #1) ([`598ffb0`](https://github.com/sorinirimies/tui-slider/commit/598ffb081aeee0167cea0ba09257dd86f95012d9))

### 🔧 Chores

- **justfile:** Push/pull current branch instead of hardcoded main ([`f8c9ea6`](https://github.com/sorinirimies/tui-slider/commit/f8c9ea6a1664937e544253e4eb9ddf70d20f36fd))
- **justfile:** Skip unconfigured remotes in *-all recipes ([`b1b5422`](https://github.com/sorinirimies/tui-slider/commit/b1b5422aa28681bede17fccd2476ce2a8300d698))

## [0.4.0](https://github.com/sorinirimies/tui-slider/compare/v0.3.5...v0.4.0) — 2026-10-14

### ✨ Features

- Make theming an optional "theme" feature ([`dbb0c8a`](https://github.com/sorinirimies/tui-slider/commit/dbb0c8a5e8443731d51af5cbc9804df6605494e7))
- Shared theming via tui-nuances ([`5b1f9ad`](https://github.com/sorinirimies/tui-slider/commit/5b1f9add34ad1c658a7c12842370bbbc4832c8c9))

### 📚 Documentation

- Re-record demos showing results only; reference tui-nuances version ([`abd67dc`](https://github.com/sorinirimies/tui-slider/commit/abd67dc875e247f8e36ac419bab209a971b1248d))

### 🔄 CI and release

- Prebuilt Nushell, cargo-deny + cargo-audit security workflow; add cargo-fuzz targets ([`3c93e2c`](https://github.com/sorinirimies/tui-slider/commit/3c93e2c342de4f540ac9db952e4e5230f21848dd))
- **security:** Add cargo-audit workflow and just audit recipe ([`29eae2c`](https://github.com/sorinirimies/tui-slider/commit/29eae2c40f64ae19de96fd8a62cdb0fbb0e251d6))

### 🔧 Chores

- Depend on tui-nuances 0.1.6 from crates.io ([`4f24c1a`](https://github.com/sorinirimies/tui-slider/commit/4f24c1af9f2a417790869b59946fd8088f782435))
- Depend on tui-nuances 0.1.6 ([`9c64079`](https://github.com/sorinirimies/tui-slider/commit/9c6407963d2dd1ce8bcdc7fa578c176cf513ea76))
- Depend on tui-nuances 0.1.5 ([`9b0d77f`](https://github.com/sorinirimies/tui-slider/commit/9b0d77fa3dfe13b297b16dbdf93787fc21ace2b0))
- **just:** Add force-push recipes (push-all-force, per-remote, tags, sync-all-gitea) ([`09c5e9d`](https://github.com/sorinirimies/tui-slider/commit/09c5e9d086656ee4e7b3f31435cd76ba2715df97))

## [0.3.5](https://github.com/sorinirimies/tui-slider/compare/v0.3.4...v0.3.5) — 2026-10-10

### 🐛 Bug fixes

- **scripts:** Drop deprecated str downcase; exit non-zero when bump is aborted ([`46c3a8f`](https://github.com/sorinirimies/tui-slider/commit/46c3a8f969b9663180e802bc4d9fc834bc635a76))
- **ci:** Gate nightly-update has_changes on Cargo.lock only ([`807bc03`](https://github.com/sorinirimies/tui-slider/commit/807bc0321dec53427a61e0952910346a7c964988))

### 🔄 CI and release

- Release only on real Cargo.toml dependency changes; lock-only updates merge without release ([`09debc7`](https://github.com/sorinirimies/tui-slider/commit/09debc77c2ad812f76146873bfb42e9487147f8e))

## [0.3.4](https://github.com/sorinirimies/tui-slider/compare/v0.3.3...v0.3.4) — 2026-09-07

### 🐛 Bug fixes

- Harden slider rendering and validation ([`417e3f8`](https://github.com/sorinirimies/tui-slider/commit/417e3f8b2c1cb891e7e6e6f78d8cd7d92b60cbe4))
- **ci:** Secrets context not allowed in step-level if: on auto-release.yml ([`cebea12`](https://github.com/sorinirimies/tui-slider/commit/cebea122640a2ad4419aa3722989ab26ad26308d))
- **scripts:** Sync Cargo.lock inside release_prepare.nu ([`d2ab275`](https://github.com/sorinirimies/tui-slider/commit/d2ab275bacbf649af2e298985b2df391ab7892ca))
- Sync Cargo.lock tui-slider entry to 0.3.3 ([`d5219dd`](https://github.com/sorinirimies/tui-slider/commit/d5219ddb026794e951a108cfe6318e77188c6471))

### 🔄 CI and release

- Automate nightly dependency patch releases ([`51acd1b`](https://github.com/sorinirimies/tui-slider/commit/51acd1b461571a9ee078943b879d3a4edef879d3))

## [0.3.3](https://github.com/sorinirimies/tui-slider/compare/v0.3.2...v0.3.3) — 2026-08-05

### ✨ Features

- **ci:** Auto-release when dependency-update PR merges ([`f9fdffd`](https://github.com/sorinirimies/tui-slider/commit/f9fdffd3e546463c9af74a3ebd3f11e1e1d03d1c))

### 🐛 Bug fixes

- **scripts:** Correct nu regex bugs breaking version bump and release prep ([`ef38522`](https://github.com/sorinirimies/tui-slider/commit/ef385225262e0ef3c664f2f6e63f274d1d608801))

### 📦 Dependencies

- Update Cargo.lock and add nightly dependency update workflow ([`10b04b0`](https://github.com/sorinirimies/tui-slider/commit/10b04b0f81cb982b8d9145f8124494377ee0b389))

## [0.3.2](https://github.com/sorinirimies/tui-slider/compare/v0.3.0...v0.3.2) — 2026-03-11

### 🔧 Chores

- **.zed:** Add development rules and gitignore ([`c728bb9`](https://github.com/sorinirimies/tui-slider/commit/c728bb9dc87382991fc195ca25b465747f091ba9))

## [0.2.6](https://github.com/sorinirimies/tui-slider/compare/v0.2.5...v0.2.6) — 2025-12-06


