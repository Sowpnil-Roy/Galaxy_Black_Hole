<div align="center">

<a href="https://sowpnil-roy.github.io/Galaxy_Black_Hole/">
  <img src="thumb.jpg" alt="Kerr black hole with a glowing accretion disk bent around its shadow" width="100%" />
</a>

# 🕳️ Galaxy Black Hole

### A spinning Kerr black hole, ray-traced live in your browser

*Every pixel is a ray of light, followed backwards through the black hole's gravity.*

<br/>

[![Live Demo](https://img.shields.io/badge/▶_LIVE_DEMO-Open_the_black_hole-ffc48a?style=for-the-badge&labelColor=04050a)](https://sowpnil-roy.github.io/Galaxy_Black_Hole/)

![WebGL](https://img.shields.io/badge/WebGL-GLSL_shaders-990000?style=flat-square&logo=webgl&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-Single_file-E34F26?style=flat-square&logo=html5&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-0-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

---

## ✨ What is this?

This is a real-time simulator of a **Kerr black hole**: a black hole that spins. Instead of drawing a picture of a black hole, it actually traces light rays through the curved spacetime around one, the same way physicists render black holes for films and research.

The result is the famous look you know from *Interstellar*: a glowing disk of hot gas that seems to wrap **over and under** the black hole's dark shadow, because gravity bends the light coming from behind it.

<table>
<tr>
<td width="50%">

### 🌀 What you'll see
- **Gravitational lensing:** the back of the disk bent up and over the shadow
- **Doppler beaming:** gas moving toward you glows brighter and bluer
- **Photon ring:** a thin ring where light orbits the hole
- **Einstein ring:** a star behind the hole smeared into a circle
- **Frame dragging:** spacetime itself twisted by the spin

</td>
<td width="50%">

### 🎮 What you can do
- **Tour:** a short labelled walkthrough of the picture
- **Orbit:** drag to fly around the black hole
- **Presets:** Edge, Film, Pole, Close and No spin
- **Tweak:** spin, heat, Doppler, speed and exposure
- **Fall in:** let go and fall through the event horizon 🫣

</td>
</tr>
</table>

---

## 🚀 Try it

**Online:** 👉 **[sowpnil-roy.github.io/Galaxy_Black_Hole](https://sowpnil-roy.github.io/Galaxy_Black_Hole/)**

**Offline:** it's a single self-contained file, so there is nothing to install.

```bash
git clone https://github.com/Sowpnil-Roy/Galaxy_Black_Hole.git
cd Galaxy_Black_Hole
# then just open index.html in Chrome, Edge, Firefox or Safari
```

> 💡 Works best on a computer with a decent GPU. On slower devices, set **Sharpness** to `50%`.

---

## ⌨️ Controls

| Input | Action |
|:---:|---|
| `drag` | Orbit the hole (while falling: look around) |
| `scroll` / `pinch` | Zoom (while falling: widen the view) |
| `← → ↑ ↓` | Orbit and zoom from the keyboard |
| `F` | Fall in, or climb back out |
| `T` | Play the tour |
| `L` | Show labels on the picture |
| `Space` | Pause |
| `R` | Reset everything |
| `H` | Hide everything but the picture |
| `P` | Show frame rate and resolution |

---

## 🔭 The physics, in short

| Concept | In this simulator |
|---|---|
| **Kerr metric** | Describes spacetime around a spinning black hole. Light rays are integrated through it in Kerr–Schild coordinates. |
| **Event horizon** | The point of no return. Its size changes with the spin. |
| **Photon sphere** | Where light can orbit the hole. Shown live as *"Light can orbit at"*. |
| **ISCO** | The innermost stable circular orbit, where the disk's inner edge sits. |
| **Units** | Lengths are in M = GM/c², the natural scale of a black hole. |

The **Spin** slider goes from `0` (a still Schwarzschild hole) up to `0.998`, close to the fastest a real black hole can turn.

---

## 🛠️ Built with

- **WebGL + GLSL** for the geodesic ray tracer, running on your GPU
- **Vanilla JavaScript** for the camera, tour and controls
- **HTML + CSS** for the interface

No frameworks, no libraries, no build step. Just one `index.html`.

---

<div align="center">

### 👨‍💻 Made by [Sowpnil Roy](https://github.com/Sowpnil-Roy)

*A dreamer who codes, from Bangladesh* 🇧🇩

If you liked it, consider giving it a ⭐. It means a lot!

[![GitHub](https://img.shields.io/badge/GitHub-Sowpnil--Roy-181717?style=flat-square&logo=github)](https://github.com/Sowpnil-Roy)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sowpnil_Roy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/sowpnil-roy-7a95261b4/)

</div>
