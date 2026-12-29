<p align="center"><img src="assets/banner.svg" alt="Famousda, high school memories" width="100%"></p>

## <img src="assets/about.svg" width="22" alt=""> About

Famousda is our class website, made to keep our high school memories in one place.

## <img src="assets/pages.svg" width="22" alt=""> What's inside

| Section | Content |
|---|---|
| Home | Welcome page |
| About Us | About the class |
| Teacher | Our homeroom teacher, with an interactive 3D lanyard |
| Students | Class members |
| Album | Photo memories |
| Playlist | Music player |
| Mini Games | Slide puzzle |

## <img src="assets/tech.svg" width="22" alt=""> Built with

- HTML, CSS, and JavaScript
- React and Three.js for the lanyard
- GSAP and Lenis for animation and smooth scrolling
- Feather and Lucide icons
- Python (Tkinter) for a desktop version of the puzzle

## <img src="assets/run.svg" width="22" alt=""> Run it locally

```bash
git clone https://github.com/karenarchives/Famousda.git
cd Famousda
python -m http.server 8000
```

Open `http://localhost:8000`. You can also use the **Live Server** extension in VS Code. An internet connection is needed because some libraries load from a CDN.

To play the desktop puzzle:

```bash
python game.py
```

## <img src="assets/folder.svg" width="22" alt=""> Project structure

```text
Famousda/
├── index.html      main page
├── game/           browser puzzle
├── lanyard/        lanyard images
├── image/          photos
├── cover/          song covers
├── music/          songs
├── video/          videos
└── game.py         desktop puzzle
```

## <img src="assets/credit.svg" width="22" alt=""> Credits

- Original creator: [vertusoutempest250-png](https://github.com/vertusoutempest250-png)
- Maintained by: [karenarchives](https://github.com/karenarchives)
