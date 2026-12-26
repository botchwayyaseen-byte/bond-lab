# Bond Lab

An interactive 3D chemistry lab that runs in the browser.

I grew up learning chemistry by imagining it: atoms moving, electrons jumping, bonds forming and breaking. I built Bond Lab so young students can see all of that instead of only imagining it.

**Live demo:** `https://<your-username>.github.io/bond-lab/` (after you turn on GitHub Pages, see below)
**Walkthrough video:** [media/walkthrough.mp4](media/walkthrough.mp4)

## What it does

- **Landing page** with a rotating slideshow of atoms, ions, molecules and drugs.
- **Simple chemical bonds:** ionic, covalent, coordinate, hydrogen and metallic examples, animated step by step.
- **Reactions:** acid–base and carbon chemistry, showing bonds breaking and atoms moving.
- **Known drugs:** real 3D structures (levodopa, benserazide, carbidopa, dopamine, aspirin, paracetamol, ibuprofen, caffeine, metformin, penicillin G, folic acid) and the levodopa-to-dopamine reaction.
- **Periodic table:** pick two elements and the lab predicts and animates their bond.
- **Drug designer:** build a molecule from atoms and ring pieces. Bonds that are possible glow green. Impossible ones glow red and shake, with the reason shown. The formula and molecular weight update as you build.
- Dark and light themes.

## Run it

No build step is needed. Open `index.html` in a browser, or use the Live Server extension in VS Code. An internet connection is required, because three.js and the fonts load from a CDN.

### Publish with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, the site is live at `https://<your-username>.github.io/bond-lab/`.

## Project structure

| Path | Purpose |
|---|---|
| `index.html` | The whole app: page, styles and JavaScript in one file |
| `tools/generate_drugs.py` | Creates the 3D drug coordinates with RDKit (optional) |
| `media/walkthrough.mp4` | Narrated walkthrough video |

## Limits

Bond Lab uses simplified teaching models. Molecule shapes come from computed low-energy conformations, element pairings are predicted from electronegativity and typical valence, and the designer uses simple valence and bonding rules with an approximate spring layout. It does not model real reaction mechanisms, binding or pharmacology, and it is **not for laboratory or clinical decisions**.

## Built with

[three.js](https://threejs.org/) (MIT) for the 3D graphics and [RDKit](https://www.rdkit.org/) (BSD) to generate molecule coordinates. Fonts: Bricolage Grotesque, Figtree and JetBrains Mono (SIL Open Font License) via Google Fonts.

## Author

Yaseen Botchway, Department of Bioengineering, Abdullah Gül University.

## License

[MIT](LICENSE)
