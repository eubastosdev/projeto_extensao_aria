[Português](README.md) · **English**

# Web para Todos (Web for Everyone)

**Digital accessibility starts when everyone is considered.**

An educational website about digital accessibility, created as a university outreach project. It explains the barriers people with disabilities face on the web and lets visitors compare an interface that has a barrier with its corrected version. The site is in Portuguese.

**Live:** [webparatodos.vercel.app](https://webparatodos.vercel.app)

## Why this project exists

Studying, working and using services depend more and more on the internet, yet many interfaces assume that everyone sees, hears and uses a mouse in the same way. An image without a description or a video without captions is enough to stop someone from completing a task.

These barriers are not in people: they come from design choices. That is why the site shows the problem and also ways to solve it.

## What you will find

- **Accessibility:** what it is and the four WCAG principles
- **People and barriers:** examples related to vision, hearing, mobility and comprehension
- **Video:** a presentation with captions and a transcript; the version in Libras (Brazilian Sign Language) is in production
- **Lab:** compare a barrier with its accessible alternative and see the code
- **Quiz:** a review of the main ideas
- **Workshop:** an outline for bringing the topic to classes and events

The content is meant for the general public, students, educators and people who build digital products.

## Accessibility features

- Full keyboard navigation with visible focus
- Semantic structure
- Text size adjustment, high contrast and link highlighting
- Reading preferences saved in the browser
- Support for `prefers-reduced-motion`

### How it was checked

- **axe-core**, with the WCAG 2.2 level AA rules, at 320, 375, 768, 1024 and 1280 px: no violations
- **Manual testing** of Tab key navigation, focus contrast, text at maximum size and high contrast mode
- **Player** tested with the real video and captions

The site has **not yet been tested** with real screen readers or by people with disabilities. Automated tests find only part of the problems.

## Tech stack

HTML5 · CSS3 · JavaScript · WebVTT, with no framework or build step

## Getting started

Clone the repository and open `projeto_extensao_aria/index.html` in your browser:

```bash
git clone https://github.com/eubastosdev/projeto_extensao_aria.git
```

To seek through the video, use a local server that accepts partial requests, such as the Live Server extension for VS Code.

## Project structure

```text
index.html         Single page with every section
css/styles.css     Styles, high contrast and small screens
js/main.js         Reading settings, lab, quiz and player
images/            Site icon and video covers
legendas/          Captions in .vtt (used by the player) and .srt
videos/            Main video
```

Once `videos/video-libras.mp4` is added, the site will show it next to the main video, with synchronized playback.

## Authorship and licenses

Created by **Luiz Ricardo** ([@eubastosdev](https://github.com/eubastosdev)).

- **Code:** [MIT License](LICENSE-MIT.txt)
- **Texts, script, captions and illustrations:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including commercially, as long as you give credit, link to the license and indicate changes
- **Main video:** generated with HeyGen, using a synthetic avatar and voice, from an original script; the file follows HeyGen's terms

Details are in [LICENSE.md](LICENSE.md) (in Portuguese).

## References

- [WCAG at a glance, W3C WAI](https://www.w3.org/WAI/standards-guidelines/wcag/glance/)
- [Accessible media, W3C WAI](https://www.w3.org/WAI/media/av/)
