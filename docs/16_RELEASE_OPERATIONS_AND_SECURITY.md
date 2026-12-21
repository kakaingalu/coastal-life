# 16 — Release Operations, Security and Privacy

## 1. Release model

The first release is a static browser application. The browser performs rendering and gameplay locally. GitHub stores source and history; static hosting serves built files. No long-running backend, database, account system or cloud GPU is required.

Cloudflare Pages is the preferred hosting direction, but do not create production resources, configure a custom domain or publish a public release without owner approval.

## 2. Reproducible project setup

When the app shell is implemented, provide documented scripts equivalent to:
- npm install / npm ci for dependency installation.
- npm run dev for local development.
- npm run build for production output.
- npm run preview for local production-build inspection.
- npm run test for automated tests once configured.
- npm run lint or equivalent only when a lint configuration is adopted.

Commit the lockfile. Pin Node to a supported project version using a documented version file or package metadata. Keep dependencies limited and review major upgrades. A clean checkout must be sufficient to recreate the build without a developer's private files.

## 3. Build and deployment

- Output a static dist/ directory.
- Confirm asset paths work from the configured deployment base path.
- Do not rely on a local filesystem path at runtime.
- Do not include development debug data or raw source datasets in the public bundle.
- Use a preview deployment for review before production.
- Keep deployment configuration in version control without secrets.
- Verify the deployed URL after every public release.
- Retain the previous known-good release so rollback is possible.

No production domain or account configuration is assumed by this specification.

## 4. Public repository security

The repository is intentionally public. Treat all commits, branches, issues and pull-request content as public.

Never commit:
- API tokens, passwords, private keys or credentials;
- .env files or machine-specific settings;
- personal contact data or private location data;
- private imagery, licensed source data that cannot be redistributed, or purchased assets outside their terms;
- unreviewed exports containing hidden metadata.

Use placeholder values in examples. If a secret is accidentally committed, removing the latest file is not enough: revoke/rotate the secret and follow Git history cleanup guidance with owner approval.

## 5. Client-side security boundaries

The first game has no privileged server. Do not place secrets or trusted business logic in the client. Treat local save data, query parameters, imported files and external assets as untrusted inputs. Validate schemas, clamp numeric values, restrict asset paths to the intended application origin/root and avoid dynamic code execution.

Use textContent or safe DOM APIs for UI strings. Do not inject unsanitised text as HTML. Limit external network requests to documented asset/data sources. Avoid third-party analytics or tracking by default.

## 6. Privacy

The MVP should not collect accounts, names, phone numbers, exact user location, payment data or personal profiles. Do not add analytics that identify users. Local progress stays in the browser profile. Provide a clear Reset Local Save action and explain that browser storage can be cleared by the user/browser.

Do not request geolocation permission. The game world is a fixed authored geographic area and does not need the player's real-world location.

## 7. Local save resilience

Save only lightweight settings and progress. Version the schema, validate values, handle storage denial/quota/corruption, and fall back to a clean start. A failed save should show a non-blocking warning rather than crash gameplay. Do not write every frame.

## 8. Third-party notices and credits

Include a visible Credits screen and bundled third-party notices where required. Each shipped data/asset entry must resolve to the licence and attribution information in docs/12 and data/manifests/. Recheck licences before public release; access terms can change and individual source products may have different licences.

## 9. Versioning and release notes

Use a simple semantic version for the app once the first release is tagged. Each release note states:
- version and commit;
- new functionality;
- changed data/assets and attribution changes;
- known issues/limitations;
- browser/device test summary;
- rollback reference.

Do not tag a release that has not passed the required acceptance gates.

## 10. Operational recovery

Document how to redeploy the previous static build. Keep source and generated data reproducible from recorded inputs. If a hosted deployment is broken, rollback rather than introducing a rushed backend or unrelated infrastructure.

## 11. Public MVP release checklist

Before publishing:
- owner approves the scope, playable boundary, URL and release note;
- clean production build succeeds;
- browser smoke test passes;
- full player journey passes;
- low-quality performance test is recorded;
- geographic data has been checked;
- assets/data/licences and attribution are complete;
- no secrets, private data or restricted source files are shipped;
- reset-save and error recovery work;
- credits, known limitations and feedback path are present;
- previous release can be restored.

## 12. Future infrastructure

Only introduce accounts, cloud saves, multiplayer, hosted APIs, telemetry, online leaderboards, payment systems or live services after a concrete user need is proven and a separate architecture/security/privacy review is approved.
