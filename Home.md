# Project documentation

This is the permanent documentation source for the personal/business Email Signature Generator. Updated 2026-09-25 on develop. Production remains on main until a reviewed release. Wiki pages mirror this directory; edit these files first.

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

