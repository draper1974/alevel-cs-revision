# Computer Science Revision Hub – Cambridge International A Level (9618)

One self-contained HTML revision resource per chapter. The hub page (`index.html`) links to every resource; each resource lives in its own folder as `index.html`.

Live site: https://draper1974.github.io/alevel-cs-revision/ · All courses: https://draper1974.github.io/

| Folder | Resource | Chapter | Paper |
|---|---|---|---|
| `ch13-bit-vault/` | Bit Vault | 13 Data Representation | 3 |
| `ch14-packet-run/` | Packet Run | 14 Communication and Internet Technologies | 3 |
| `ch15-chip-builder/` | Chip Builder | 15 Hardware and Virtual Machines | 3 |
| `ch16-control-room/` | The Control Room | 16 System Software – Process Management (Part 1) | 3 |
| `ch16-page-fault/` | Page Fault | 16 System Software – Memory Management (Part 2) | 3 |
| `ch16-compiler/` | The Compiler | 16 System Software – Translation Software (Part 3) | 3 |
| `ch17-courier/` | The Courier | 17 Security (Part 1) | 3 |
| `ch17-whose-key/` | Whose Key? | 17 Security – Encryption Keys (Part 2) | 3 |
| `ch17-be-eve/` | Be Eve | 17 Security – Attacks and Defences (Part 3) | 3 |
| `ch18-machine-minds/` | Machine Minds | 18 Artificial Intelligence | 3 |
| `ch20-class-act/` | Class Act | 20 Further Programming – Object-Oriented Programming (Part 1) | 4 |
| `ch20-object-factory/` | Object Factory | 20 Further Programming – OOP in Python (Part 2) | 4 |
| `ch20-machine-room/` | The Machine Room | 20 Further Programming – Low-Level and Imperative Programming (Part 3) | 4 |
| `ch20-case-closed/` | Case Closed | 20 Further Programming – Declarative Programming (Part 4) | 4 |

## Adding a new resource
1. Create a new lowercase folder, e.g. `ch19-new-resource/`.
2. Put the resource file in it and rename it to `index.html`.
3. Add a card for it in the root `index.html`.

Folder names are case-sensitive on GitHub Pages, so keep them lowercase.

## Course bar and saved progress

Every resource's `index.html` has three small additions. Keep them if a file is ever replaced, or add them again:

- a `<nav id="cshub-bar">` straight after `<body>` – "All chapters", "Reset progress" and "Next" links, with its `<style id="cshub-style">` in the `<head>` (plus the tab icon and link-preview `<meta>` tags);
- a `<script>window.CSHUB=…</script>` straight after the bar, naming the course, folder and save key;
- a `<script id="cshub-progress">` just before `</body>` that reads the resource's own saved best scores and writes a short summary to `localStorage['cshub-progress']`, which the hub pages and https://draper1974.github.io/ read to show progress bars.

`404.html` is the "page not found" page.
