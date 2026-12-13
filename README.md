# PocketHook Mac Server

A menu bar app that turns a Mac into a private server for your household or a small team. Everyone uses it from the [PocketHook iPhone app](https://apps.apple.com/app/pockethook/id6761634641): their own place, personal and shared assistants, mail, scheduled tasks and voice calls. You choose the models and the accounts; the data stays on your Mac.

**[Download the latest version](https://github.com/pockethook-app/pockethook-mac-server/releases/latest)**

Free beta. This repository holds only the ready-to-run downloads; the source code is not published.

## Requirements

- A Mac with Apple silicon running macOS 27.0 or later.
- A model to answer with: Apple's on-device model, or an account with a provider you choose.
- The PocketHook app on each iPhone that will use the server.

## Install

1. Download the disk image (`.dmg`) from the [latest release](https://github.com/pockethook-app/pockethook-mac-server/releases/latest).
2. Open it and drag PocketHook to the Applications folder.
3. Eject the disk image and open PocketHook from Applications.

The guided setup takes you from there to a first assistant on your iPhone.

Every disk image is signed with an Apple Developer ID certificate and notarized by Apple.

## Updates

PocketHook updates itself from the releases on this page. It checks about every 4 hours and installs a new version when nothing is under way, such as a call or a running task. You can turn either off in Maintenance › Keep running › Updates. Each release has its notes in English and Spanish.

## Documentation

- [Installing and updating](https://github.com/pockethook-app/pockethook-docs/blob/main/mac-server/install-and-updates.md)
- [Setup and pairing](https://github.com/pockethook-app/pockethook-docs/blob/main/mac-server/setup-and-pairing.md)
- [Troubleshooting](https://github.com/pockethook-app/pockethook-docs/blob/main/mac-server/troubleshooting.md)
- [All the Mac Server pages](https://github.com/pockethook-app/pockethook-docs/blob/main/mac-server/README.md)

PocketHook also has a built-in guide that works offline.

## Problems and questions

Ask questions and share ideas in [Discussions](https://github.com/pockethook-app/pockethook-mac-server/discussions). Report a bug by opening an [issue](https://github.com/pockethook-app/pockethook-mac-server/issues), or write to [info@pockethook.app](mailto:info@pockethook.app). Please don't post logs, keys or anything private in either.

To report a security problem, write to info@pockethook.app instead of opening a public issue.

## More

- [pockethook.app](https://pockethook.app/mac-server/)
- [PocketHook for iPhone](https://apps.apple.com/app/pockethook/id6761634641)
- [PocketHook SDK](https://github.com/pockethook-app/pockethook-sdk), to build your own server

PocketHook Mac Server is free to use under the [PocketHook Terms of Use](https://pockethook.app/terms/) ([privacy policy](https://pockethook.app/privacy/)). It is not open source: see [LICENSE](LICENSE). The open-source software it is built with is listed, with its licences, in the app under Updates › «Acknowledgements».
