# Release Checklist

Use this checklist before creating a public release.

## 1. Preflight

- [ ] Confirm working tree is clean: `git status --short`
- [ ] Confirm target branch is up to date: `git pull --ff-only`
- [ ] Confirm module version in `gradle.properties` is set correctly (`moduleVersion=...`)
- [ ] Verify that `/system/webdev/*` is available on the target Gateway. If Event Streams is installed and enabled, also verify that `/system/eventstream/*` is available.

## 2. Quality Gates

- [ ] Run full build and tests: `./gradlew clean build`
- [ ] Run the hosted-file smoke test against a test Gateway:
  - `./scripts/parity_phase2_live.sh http://localhost:8088 webcompat_live_parity`
- [ ] (Optional) Run targeted smoke test:
  - `./scripts/smoke_webdev.sh http://localhost:8088 webcompat_live_parity text GET 200`

## 3. Signing

- [ ] Build release artifact:
  - `./gradlew clean build`
  - `./scripts/sign-module.sh`
- [ ] Verify signed artifact:
  - `unzip -l webcompat-build/build/webdev-compat.modl | grep -E 'certificates.p7b|signatures.properties'`

## 4. Tag and Stage

GitHub release workflow triggers on tags matching `v*`.

- [ ] Commit release changes:
  - `git add -A`
  - `git commit -m "release: vX.Y.Z"`
- [ ] Create annotated tag matching `moduleVersion`:
  - `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
- [ ] Push branch and tag:
  - `git push origin main`
  - `git push origin vX.Y.Z`
- [ ] Verify GitHub Actions `Build and Release` succeeded and attached the `.modl` artifact to a **draft** release

## 5. Verify and Publish

- [ ] The hosted runner generates a temporary signing key. Before publication, replace the draft asset with the module signed using the retained release key. Verify the certificate fingerprint and all payload signatures.
- [ ] Install the exact draft download on a disposable Gateway and run the hosted-file smoke test above. Keep the release in draft if any checks fail.
- [ ] Document certificate changes and compatibility, publish the draft, then compare the public download checksum to the tested file.

## 6. Post-Release

- [ ] Install module in staging/production gateway and verify representative endpoints
- [ ] Record release notes/changelog entry
- [ ] If signed release was required, verify consumers received signed artifact
