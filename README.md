# Sonivestigia Project

Exploring sound through science, technology, and art.

A bilingual static portal connecting the acoustic analysis library and its research and art projects. No JavaScript, build tools, external fonts, analytics, or CDN resources are used by the portal.

音響解析ライブラリと、それを基盤とする研究・芸術プロジェクトをつなぐ日英対応のポータルです。

## Projects / プロジェクト

| Project | Source | Public access |
| --- | --- | --- |
| Sonivestigia | [GitHub](https://github.com/sai8951/sonivestigia) | [PyPI](https://pypi.org/project/sonivestigia/) |
| Sonivestigia Analysis | [GitHub](https://github.com/sai8951/sonivestigia-analysis) | [Browser prototype](https://sai8951.github.io/sonivestigia-analysis/) (not formally released) |
| Vox Picta | [GitHub](https://github.com/sai8951/vox-picta) | [Browser app](https://sai8951.github.io/vox-picta/) |
| Sonus Pictus | [GitHub](https://github.com/sai8951/sonus-pictus) | In development; no public app linked |

The descriptions and statuses are based on the four default-branch READMEs as retrieved on 2026-12-29. Vox Picta and Sonivestigia Analysis returned HTTP 200 and their page titles matched. The Analysis README still describes an unreleased working prototype; the reachable browser version is therefore labeled a prototype. The Sonus Pictus and Sonivestigia GitHub Pages candidate URLs returned HTTP 404. The PyPI JSON API confirmed Sonivestigia 0.2.0. The package landing page returned a client challenge, but the package name and version were verified via the API.

## Preview locally / ローカル確認

Open `index.html` directly in a browser, or run from this directory:

```sh
python3 -m http.server 8148 --bind 127.0.0.1
```

Open <http://127.0.0.1:8148/>.

The language switch uses HTML radio controls and CSS. English is selected by default; the Japanese setting is not persisted by the portal. All links work without JavaScript.

## Deploy / 公開

After reviewing the local preview, copy these four files into the root of the new `sai8951/sonivestigia-project` repository.

```text
index.html
style.css
README.md
.nojekyll
```

Commit and push only when ready. In GitHub, go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/ (root)**. Save.

Expected URL: <https://sai8951.github.io/sonivestigia-project/> (not published by this deliverable).

## Maintenance / メンテナンス

Each project is one article in `index.html`. Update its English and Japanese descriptions, development status and links together. Styling is in `style.css`. The decorative signal is not a measured waveform.

Created by Sayaka Iwano ([@sai8951](https://github.com/sai8951)).
