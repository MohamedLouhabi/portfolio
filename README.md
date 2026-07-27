# Mohamed Louhabi — Portfolio

A cinematic, scroll-driven 3D portfolio. Scrolling moves a camera along a fixed
path around an animated 3D guide, who reacts as you go: he idles, walks between
shots, talks through the about section, points at the work, and cheers when you
open a project.

**Live:** https://mohamedlouhabi.github.io/portfolio/

---

## The five shots

Scroll position drives everything — there is no page navigation, only camera
movement between five framed shots.

| # | Shot | What happens |
|---|---|---|
| 0 | Opening | Wide establishing frame, title card |
| 1 | About | The guide turns and talks to camera |
| 2 | Skills | Proficiency bars fill as the panel enters |
| 3 | Projects | Seven cards; live ones open on click |
| 4 | Contact | Email, social links, end card |

Clicking the guide himself gets you a secret.

---

## How it is built

One file. `index.html` holds the markup, the styles and the whole render loop —
no build step, no bundler, no framework. Open it in a browser and it runs.

- **Three.js r128** and **GLTFLoader**, both from CDN
- A `.glb` character with ten animation clips cross-faded by an `AnimationMixer`
- Camera keyframes interpolated against scroll progress with a custom easing curve
- A raycast hit proxy around the character so clicks on him register
- Screen-projected speech bubble that tracks his head position
- Custom cursor, HUD readouts, and a scroll progress track

Everything degrades on mobile: the custom cursor is dropped, panels become
full-width and scrollable, and `prefers-reduced-motion` disables the animated
flourishes.

---

## Assets

`assets/` holds the character and its animation clips, exported from FBX and
optimised to GLB:

```
idle_opt.glb        the rigged character + idle clip (5.3 MB)
walking_anim.glb    talking_anim.glb    waving_anim.glb
pointing_anim.glb   victory_anim.glb    bow_anim.glb
lookaround_anim.glb secret_anim.glb
fall_anim.glb       land_anim.glb
```

Animation clips ship without their own skin — only the tracks — which is why
they are a few dozen kilobytes each while the base model carries the geometry.

The source `.fbx` files are deliberately not committed; they are roughly 45 MB
apiece and nothing at runtime needs them.

---

## Running it locally

`GLTFLoader` fetches over HTTP, so opening the file directly with `file://`
will fail on the model load. Serve the folder instead:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploying

GitHub Pages serves `main` from the repository root. Push to `main` and the
live site follows a minute later.

---

## Contact

**mohamed.louhabi.work@gmail.com** · [github.com/MohamedLouhabi](https://github.com/MohamedLouhabi)
