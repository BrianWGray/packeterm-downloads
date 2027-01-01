# Packeterm downloads

Packeterm is a packet radio app for the Mac: sessions with BBSs and nodes, APRS, mail and more, through a TNC or a radio.

**[Download the newest version](https://github.com/BrianWGray/packeterm-downloads/releases/latest)**

It needs macOS 13 or later, on a Mac with an Intel or Apple silicon processor. Transmitting needs an amateur radio license.

## Install

1. Download the file that ends with `.dmg` and open it.
2. Drag Packeterm to the Applications folder.
3. Open it there. macOS asks once whether you want to open an app from the Internet.

For a new version, quit Packeterm and do the same again. Your settings stay.

## Problems

[Tell us here](https://github.com/BrianWGray/packeterm-downloads/issues), with the version of Packeterm and of macOS, and your radio and TNC.
Everybody can read that, so leave out passwords.

## Check a download

Each version is signed with the author's Apple Developer ID and checked by Apple. macOS makes sure of that when you open it. To see it
yourself, run this in Terminal after you have installed it:

```sh
spctl --assess --type execute -vv /Applications/Packeterm.app
```

It has to say `accepted`, `source=Notarized Developer ID` and the team `V4Y844QWYX`.

`SHA256SUMS` has the hashes of the other files. With all three in Downloads, this checks them:

```sh
cd ~/Downloads && shasum -a 256 -c SHA256SUMS
```

The file that ends with `.cdx.json` is the software bill of materials (CycloneDX).

Packeterm is under the Apache License 2.0. The license and the notices of the software in it are inside the app.
