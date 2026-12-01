**EON Download Manager** — downloads that finish. Several connections per file, resume after anything, a new link for an expired one, your browser's downloads and the videos a page plays. Free, open source, no account, no telemetry.

Early alpha (formats `v0`): for trying out.

**Install:** download the file for your system and run it; nothing else is needed. For the browser: in the window, *Settings → Connect browsers*, then unzip `eon-download-manager-extension-*.zip` and load it in `chrome://extensions` (Developer mode → Load unpacked). **Firefox:** open `eon-download-manager-extension-*-firefox.xpi` in Firefox and choose *Add* — Mozilla-signed, listed nowhere (added shortly after the release is published).

**Not signed yet:** Windows code signing is being arranged through SignPath Foundation. Until then Windows may warn: SmartScreen's "Windows protected your PC" (*More info* → *Run anyway*), or Defender flagging the file by a machine-learning guess such as `Wacatac!ml`. Check the file against `SHA256SUMS.txt` first. Smart App Control, if it is on, refuses unsigned downloads outright.
