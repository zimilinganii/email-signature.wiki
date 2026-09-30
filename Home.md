# Project documentation

This is the permanent documentation source for the personal/business Email Signature Generator. Updated 2026-09-30. The latest application release was merged into main through PR #2 and deployed on 2026-09-27. Wiki pages mirror this directory; edit these files first.

## Latest release

The production generator includes independent saved drafts, guided provider/method installation selectors, compact business layout, an optional address with a Maps directions link, font choices and proportional text sizing, separate business contact colors, equally styled export actions, and a compact Gmail readiness notice with a character-count badge. See [customization](Customization) and the [user manual](User-Manual).

Release: [PR #2](https://github.com/zimilinganii/email-signature/pull/2). [Successful Pages deployment](https://github.com/zimilinganii/email-signature/actions/runs/36317415637). [Open the generator](https://zimilinganii.github.io/email-signature/).

## Start here

- [Getting started](Getting-Started)
- [User manual: every copy method](User-Manual)
- [Customization](Customization)
- [Architecture and component diagram](Architecture)
- [Process and sequence diagrams](Processes)
- [Authentication](Authentication)
- [Gmail integration](Gmail-Integration)
- [Image hosting](Image-Hosting)
- [Outlook installation](Outlook-Installation)
- [Apple Mail installation](Apple-Mail-Installation)
- [Privacy and security](Privacy-And-Security)
- [Compatibility](Compatibility)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)
- [Branching and releases](Branching)
- [Deployment](Deployment)
- [Wiki maintenance](Wiki-Maintenance)
- [Contributing](Contributing)
- [Roadmap](Roadmap)

## Project purpose and status

Create personal or business signatures with live preview, safe HTML, hosted images and manual installation. Optional business-only address/location beneath the role. Business uses only a logo; personal uses a circular portrait. The Gmail OAuth adapter exists but live Google configuration/testing is still required. Outlook automation is not implemented. Manual installation is the supported baseline.

No database or backend is used. Personal and business drafts autosave to localStorage on the same browser and restore after reload. Use Reset & clear saved data on shared devices; no Google tokens are saved. Cloudinary images persist separately. Copying a new version does not update signatures already installed in email clients.

