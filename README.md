# t-modules

Modules for the terminal. The terminal's module manager reads `index.json`,
checks its signature (`index.json.sig`, ed25519) and downloads the packages
it lists, checking each file's sha256.

- `packages/<id>/` — packages up to 95 MB
- larger packages (the browser engine) are attached to a GitHub Release and
  listed by their full address

Модули для терминала. Менеджер модулей читает `index.json`, проверяет подпись
и скачивает перечисленные пакеты, сверяя sha256 каждого файла. Большие пакеты
(движок браузера) лежат во вложениях релиза.

Licence notices for the browser (Chromium/CEF) and the player (libmpv, FFmpeg —
LGPL, with where to get their source) are inside each package.

The virtual machines (`vm`) carry QEMU (GPL-2.0) with four small patches of
ours. All its sources, the patches and the build script are the archive
`vm-engine-sources-….tar` attached to the Release; the package's NOTICE.txt
names the one it was built from.
