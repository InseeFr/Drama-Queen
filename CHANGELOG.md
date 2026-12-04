# Drama - Queen

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.8.1](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.8.1) - 2026-12-03

### Fixed

- dependencies: fix critical cves

## [3.8.0](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.8.0) - 2026-11-27

### Added

- Added missing HTTP headers to improve security (CSP, X-Frame-Options, Cross-Origin-Resource-Policy, X-Content-Type-Options, Referrer-Policy, Strict-Transport-Security)

## [3.7.10](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.10) - 2026-11-25

### Changed

- Update nginx/nginx-unprivileged version

## [3.7.9](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.9) - 2026-11-10

### Changed

- upgrade devdependencies (minors & patch)

## [3.7.8](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.8) - 2026-11-05

### Changed

- upgrade dependencies : Lunatic 4.0.2

### Fixed

- upgrade all dependencies (minors & patch)

## [3.7.7](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.7) - 2026-10-26

### Changed

- Base DockerFile `nginxinc/nginx-unprivileged` to `nginx/nginx-unprivileged`

### Fixed

- Fix high cves
- Fix cves in Docker by upgrading nginx to `1.31.8-alpine`

## [3.7.6](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.6) - 2026-10-20

### Fixed

- Fix cves

## [3.7.5](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.5) - 2026-10-20

### Fixed

- Shortcuts are not more triggered twice.

## [3.7.4](https://gitlab.insee.fr/filiere-enquete/concevoir-traiter/applications/concevoir/questionnaire-enqueteur-ui/-/releases/3.7.4) - 2026-10-09

### Changed

- change the CI due to migration on Gitlab.

## [3.7.3](https://github.com/InseeFr/Drama-Queen/releases/tag/3.7.3) - 2026-10-02

### Fixed

- controls in roundabout or Loop are now handled correctly, fix by [@inseefr/lunatic@3.15.5](https://github.com/InseeFr/Lunatic/releases/tag/3.13.5)

## [3.7.2](https://github.com/InseeFr/Drama-Queen/releases/tag/3.7.2) - 2026-09-07

### Fixed

- Fix cves in Docker by upgrading nginx to `1.31.5-alpine`

## [3.7.1](https://github.com/InseeFr/Drama-Queen/releases/tag/3.7.1) - 2026-09-07

### Changed

- In review mode, it's now always possible to navigate in every modules (sequence/subsequence) through the navigation menu

### Removed

- Remove documentation and server they were no longer used

## [3.7.0](https://github.com/InseeFr/Drama-Queen/releases/tag/3.7.0) - 2026-07-08

### Changed

- Improve synchronization performance : for download step, the list of interrogations is now retrieved from local storage (given by the parent app). If there is nothing in local storage, we keep the old implementation using api. Furthermore, we now download only new interrogations, we don't download anymore the interrogations that were already locally.
- Improve synchronization performance : for upload step, we now upload only interrogations that have been locally updated since it was last sent to the server.

### Fixed

- During synchronization, when the put interrogation leads to a code 500 (server error), we now stop the synchronization as error, without trying to post in tempzone. It avoids many useless calls that would also lead to code 500.

## [3.6.2](https://github.com/InseeFr/Drama-Queen/releases/tag/3.6.2) - 2026-06-22

### Fixed

- Nomenclature field in visualize form is now correctly handled when the input is a decoded JSON string.

## [3.6.1](https://github.com/InseeFr/Drama-Queen/releases/tag/3.6.1) - 2026-06-15

### Fixed

- Fixed CVEs on dependencies

## [3.6.0](https://github.com/InseeFr/Drama-Queen/releases/tag/3.6.0) - 2026-05-29

### Changed

- Improved synchronize summary : it now correctly considers the synchronization as a success only if everything went well (avoiding false positive if synchronization was stoped during process).

## [3.5.0](https://github.com/InseeFr/Drama-Queen/releases/tag/3.5.0) - 2026-05-20

### Changed

- Added a new environment variable `VITE_TRUST_URI_DOMAINS` to specify trusted domains for visualization requests

## [3.4.0](https://github.com/InseeFr/Drama-Queen/releases/tag/3.4.0) - 2026-05-20

### Changed

- feature: expose app version for parent app (micro-frontend)

- Authentication:
  - retrive scopes for jwt token
  - new env variable: `VITE_OIDC_SCOPES` (default value `"profile,roles"`)
  - added authentication check on visualization page

## [3.3.2](https://github.com/InseeFr/Drama-Queen/releases/tag/3.3.2) - 2026-04-14

### Fixed

- Pairwise: do not display error when person is empty. Fixed by Luantic 3.13.4

## [3.3.1](https://github.com/InseeFr/Drama-Queen/releases/tag/3.3.1) - 2026-04-13

### Fixed

- Visualize route are now handle correctly all query params.
- Suggester synonyms now handle uppercase. Fixed by Lunatic 3.12.1.
- Suggester synonyms now sort correctly the results. Fixed by Lunatic 3.12.2.
- In dropdown selection, the options id is not longer displayed. Only the label is now displayed. Fixed by Lunatic 3.12.3.
- Cleaning is now working correctly for questions in loop with a list of responses options based on a variable. Fixed by Lunatic 3.13.0.
- Cleaning variables from options based on a variable. Fixed by Lunatic 3.13.1 & 3.13.3.

## [3.3.0](https://github.com/InseeFr/Drama-Queen/releases/tag/3.3.0) - 2026-02-26

### Added

- Radio, Dropdown and CheckboxOne can now have options based on a variable. Added by Lunatic 3.12.0.
- Enable Pairwise component to be paginated in a loop. Added by Lunatic 3.12.0.

## [3.2.4](https://github.com/InseeFr/Drama-Queen/releases/tag/3.2.4) - 2026-02-26

### Fixed

- Continue button is no more disabled when entering a rondabout iteration after triggering blocking controls.

## [3.2.3](https://github.com/InseeFr/Drama-Queen/releases/tag/3.2.3) - 2026-02-20

### Changed

- Upgraded React version to 19.
- Migrate routing to tanstack-router.
