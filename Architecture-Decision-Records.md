> Generated from [`docs/adr/README.md`](https://github.com/AnnabiGihed/RaidManager/blob/main/docs/adr/README.md). Edit that file in the repository: changes made in the wiki are overwritten.

| Number | Decision | Status |
| --- | --- | --- |
| 0001 | [Foundation and authentication](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0001-Foundation-authentication-and-game-data-sources) | Accepted |
| 0002 | [Use a desktop companion for character sync](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0002-Use-a-desktop-companion-for-character-synchronization) | Accepted |
| 0003 | [Publish documentation through GitHub Pages](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0003-Publish-documentation-through-GitHub-Pages) | Accepted |
| 0004 | [Use protected automatic squash merges](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0004-Use-protected-automatic-squash-merges) | Proposed |
| 0005 | [Require viewed files before approval](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0005-Require-viewed-files-before-approval) | Superseded by 0009 |
| 0006 | [Review by the operator before a peer](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0006-Review-by-the-operator-before-a-peer) | Proposed |
| 0007 | [Queue auto-merge when the operator marks a pull request ready](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0007-Queue-auto-merge-when-the-operator-marks-a-pull-request-ready) | Superseded by 0008 |
| 0008 | [Merge approved pull requests with the workflow token](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0008-Merge-approved-pull-requests-with-the-workflow-token) | Proposed |
| 0009 | [Prove reviews with meaningful comments](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0009-Prove-reviews-with-meaningful-comments) | Proposed |
| 0010 | [Read queries from the write database](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0010-Read-queries-from-the-write-database) | Proposed |
| 0011 | [Website session and API trust](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0011-Website-session-and-API-trust) | Proposed |
| 0012 | [Interactive Server rendering with Radzen](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0012-Interactive-Server-rendering-with-Radzen) | Proposed |
| 0013 | [Scalar as the API reference page](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0013-Scalar-as-the-API-reference-page) | Proposed |
| 0014 | [Mirror the documentation to the GitHub Wiki](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0014-Mirror-the-documentation-to-the-GitHub-Wiki) | Proposed |
| 0015 | [Gate pull requests on test coverage](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0015-Gate-pull-requests-on-test-coverage) | Proposed |
| 0016 | [One Epic, Feature, Story and Task hierarchy](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0016-One-Epic-Feature-Story-and-Task-hierarchy) | Superseded by 0025 |
| 0017 | [Penpot mockups for all user-interface work](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0017-Penpot-mockups-for-all-user-interface-work) | Proposed, amended by 0018 |
| 0018 | [Generate Penpot mockups and render their SVGs in the repository](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0018-Generate-Penpot-mockups-and-render-their-SVGs-in-the-repository) | Proposed, amended by 0019 |
| 0019 | [A dark design system with an app shell on every screen](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0019-A-dark-design-system-with-an-app-shell-on-every-screen) | Proposed |
| 0020 | [Fail pull requests on SonarCloud findings](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0020-Fail-pull-requests-on-SonarCloud-findings) | Proposed |
| 0021 | [Import the roster into the addon by pasting a code](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0021-Import-the-roster-into-the-addon-by-pasting-a-code) | Proposed |
| 0022 | [Check Discord roles at action time](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0022-Check-Discord-roles-at-action-time) | Proposed |
| 0023 | [Read a player's Discord servers at sign-in](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0023-Read-a-player-s-Discord-servers-at-sign-in) | Proposed |
| 0024 | [Give each community its own roles with permissions](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0024-Give-each-community-its-own-roles-with-permissions) | Proposed |
| 0025 | [Classify work items by intent, with spikes under features](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0025-Classify-work-items-by-intent-with-spikes-under-features) | Proposed, superseded in part by 0026 |
| 0026 | [Adopt the Work Management and Delivery Specification](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0026-Adopt-the-Work-Management-and-Delivery-Specification) | Proposed |
| 0027 | [Run the test environment on one OVH VPS with Docker Compose](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0027-Run-the-test-environment-on-one-OVH-VPS-with-Docker-Compose) | Proposed, amended by 0029 |
| 0028 | [Keep each environment's secrets in its GitHub environment](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0028-Keep-each-environment-s-secrets-in-its-GitHub-environment) | Proposed |
| 0029 | [Store data in PostgreSQL, one instance per environment](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0029-Store-data-in-PostgreSQL-one-instance-per-environment) | Proposed |
| 0030 | [Pair the companion with a confirmed code and a revocable device token](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0030-Pair-the-companion-with-a-confirmed-code-and-a-revocable-device-token) | Accepted |
| 0031 | [Build the WoW addon in Lua 5.1 in `src/Addon`, checked by busted, luacheck and StyLua](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0031-Build-the-WoW-addon-in-Lua-5-1-in-src-Addon-checked-by-busted-luacheck-and-StyLua) | Proposed |
| 0032 | [Build the Windows companion in Avalonia with a window and a tray icon](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0032-Build-the-Windows-companion-in-Avalonia-with-a-window-and-a-tray-icon) | Accepted |
| 0033 | [Publish the companion through the Microsoft Store from GitHub Actions](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0033-Publish-the-companion-through-the-Microsoft-Store-from-GitHub-Actions) | Proposed |
| 0034 | [Run the workflows on the owner's self-hosted runner](https://github.com/AnnabiGihed/RaidManager/wiki/ADR-0034-Run-the-workflows-on-the-owner-s-self-hosted-runner) | Accepted |
