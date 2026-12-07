# Vim Training Class Notes

![License](https://img.shields.io/github/license/svetlyobg/vim-classes)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/vim-classes)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/vim-classes)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/vim-classes)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/vim-classes)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/vim-classes)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Записки от курсовете по Vim, водени от Shawn Biddle в BuffaloLab. Това хранилище е форк на [shawncplus/vim-classes](https://github.com/shawncplus/vim-classes).

### Съдържание на уроците

| Урок | Файл със записки | Покрити теми | Видео |
| --- | --- | --- | --- |
| Урок 1 | — | Инсталиране на Vim | Няма видео |
| Урок 2 | [`beginner.md`](beginner.md) | Режими (Insert, Normal, Command), стартиране на Vim, команди за вмъкване (`i`, `I`, `s`, `S`, `a`, `A`, `o`, `O`, `C`), излизане (`ESC`, `Ctrl+[`), навигация (`hjkl`), движения (`wWbBeE`, `fFtT`), търсене (`/`, `?`, `*`, `g*`, `#`, `g#`, `n`, `N`), копиране и поставяне (`y`, `p`, `P`) | [YouTube](https://www.youtube.com/watch?v=Nim4_f5QUxA) |
| Урок 3 | [`expert-1.md`](expert-1.md) | Граматика Argument/Noun/Verb, команди за редакция (`d`, `c`, `~`, `g~`), регистри (`"<reg>`, `<C-r><reg>`, `:reg`, специални регистри), разширени движения (`()`, `{}`, `;`, `,`, `g<hjkl>`, `G`, `gg`, `[[`, `]]`, `0`, `^`, `%`, `$`), текстови обекти (`i` / `a`), отместване, undo/redo (`u`, `C-r`, `.`), работа с раздели (`:tabnew`, `gt`, `gT`, `:tabm`, `:tabc`, `:tabo`) | Повредено видео |
| Урок 4 | [`expert-2.md`](expert-2.md) | План на урока: структура на `.vimrc` и `.vim/`, mappings, макроси, основи на Vimscript, управление на плъгини с Pathogen и git submodules, използвани плъгини и източници | [YouTube](https://www.youtube.com/watch?v=2pqipq-UEwQ) |

### Структура на хранилището

```text
vim-classes/
├── .gitignore
├── beginner.md
├── CLAUDE.md
├── expert-1.md
├── expert-2.md
└── README.md
```

### Изисквания и употреба

- Можете да четете `.md` файловете директно в GitHub или локално във Vim, за да упражнявате командите върху примерите в записките:

```bash
vim beginner.md
vim expert-1.md
vim expert-2.md
```

- Файловете със записки включват Vim modeline директиви в края (например `# vim: set syn=mkd :`).

### Авторство и лиценз

Оригиналните записки принадлежат на Shawn Biddle ([shawncplus/vim-classes](https://github.com/shawncplus/vim-classes)). Оригиналното хранилище няма добавен лицензен файл, поради което в този форк не е добавян лиценз.

---

## English

Class notes from the Vim classes taught by Shawn Biddle at BuffaloLab. This repository is a fork of [shawncplus/vim-classes](https://github.com/shawncplus/vim-classes).

### Classes & Notes

| Class | Notes File | Topics Covered | Video |
| --- | --- | --- | --- |
| Class 1 | — | Installing Vim | No video |
| Class 2 | [`beginner.md`](beginner.md) | Modality (Insert, Normal, Command), starting Vim, insert commands (`i`, `I`, `s`, `S`, `a`, `A`, `o`, `O`, `C`), leaving insert mode (`ESC`, `Ctrl+[`), navigation (`hjkl`), motions (`wWbBeE`, `fFtT`), searching (`/`, `?`, `*`, `g*`, `#`, `g#`, `n`, `N`), copy/paste (`y`, `p`, `P`) | [YouTube](https://www.youtube.com/watch?v=Nim4_f5QUxA) |
| Class 3 | [`expert-1.md`](expert-1.md) | Argument/Noun/Verb grammar, common edit commands (`d`, `c`, `~`, `g~`), registers (`"<reg>`, `<C-r><reg>`, `:reg`, special registers), advanced motions (`()`, `{}`, `;`, `,`, `g<hjkl>`, `G`, `gg`, `[[`, `]]`, `0`, `^`, `%`, `$`), text objects (`i` / `a`), indentation, undo/redo (`u`, `C-r`, `.`), managing tabs (`:tabnew`, `gt`, `gT`, `:tabm`, `:tabc`, `:tabo`) | Video corrupted |
| Class 4 | [`expert-2.md`](expert-2.md) | Session outline: `.vimrc` and `.vim/` directory structure, mappings, macros, Vimscript basics, managing plugins with Pathogen and git submodules, recommended plugins and sources | [YouTube](https://www.youtube.com/watch?v=2pqipq-UEwQ) |

### Repository Structure

```text
vim-classes/
├── .gitignore
├── beginner.md
├── CLAUDE.md
├── expert-1.md
├── expert-2.md
└── README.md
```

### Requirements & Usage

- Read any `.md` file directly on GitHub, or open it locally in Vim to practice the exercises included in the notes:

```bash
vim beginner.md
vim expert-1.md
vim expert-2.md
```

- The note files include Vim modelines at the bottom (e.g. `# vim: set syn=mkd :`).

### Attribution & License

Original class notes by Shawn Biddle ([shawncplus/vim-classes](https://github.com/shawncplus/vim-classes)). The upstream repository does not specify a license, so no license file has been added to this fork.
