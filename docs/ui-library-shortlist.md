# UI library shortlist

Saved for inspection before any implementation. These are **React / Tailwind / Next.js**
libraries, so they do not plug into the native Android reader (Java, minSdk 21). They are
candidates for the public download page or a future web edition, not for the APK.

**Decision to test:** `shadcn/ui` for accessible owned components + **one** motion layer.
Stacking several animated kits is what makes an interface look sloppy.

| # | Library | URL | What it gives | Role |
|---|---------|-----|---------------|------|
| 1 | Libraries.dev | https://libraries.dev | Animated avatars, thinking indicators, voice visualizers, on-device ML models (React, SwiftUI, React Native) | Reference; voice/agent UI |
| 2 | shadcn/ui | https://ui.shadcn.com | Accessible components copied into the repo, owned by the project | **Base system** |
| 3 | 21st.dev | https://21st.dev | 12,000+ React/Tailwind components, installable by CLI or agent | Component source |
| 4 | Animate UI | https://animate-ui.com | Animated primitives for Radix, Base UI and React Aria; drop-in replacement imports | Motion candidate |
| 5 | Magic UI | https://magicui.design | Animated components and landing-page templates | Motion / landing candidate |
| 6 | Aceternity UI | https://ui.aceternity.com | 200+ copy-paste components, blocks and landing templates on Tailwind + Motion | Landing candidate |
| 7 | React Bits | https://reactbits.dev | Free open-source animated text, backgrounds and interactive cards | Effects reference |
| 8 | Motion Primitives | https://motion-primitives.com | Open-source animated interface kit for React, Next.js and Tailwind | **Preferred motion layer** |
| 9 | Cult UI | https://cult-ui.com | Open-source shadcn components, animated blocks and templates | Component source |
| 10 | affectUI | https://affectui.com | Single-file React components and screens for AI products, no dependencies | Reference |

## Shortlist

1. **shadcn/ui** — base. Components live in the repo, so the download page can stay
   lightweight and can be themed to the book's green/ivory palette.
2. **Motion Primitives** — motion layer. Restrained transitions and text effects; easy to
   remove if it starts feeling decorative.
3. **Magic UI** — only if a landing page needs a hero effect that Motion Primitives does
   not cover. Do not add both by default.

## Inspection checklist

- [ ] React 19 / Next.js 15 compatibility and active maintenance
- [ ] License and attribution requirements
- [ ] Install model: copy-in source vs runtime dependency
- [ ] Bundle cost of the specific components chosen
- [ ] Keyboard, screen-reader and focus behaviour
- [ ] `prefers-reduced-motion` support
- [ ] Theming with the existing palette: `#143A2F`, `#E6B54A`, `#F7F5EF`
- [ ] Bangla font rendering and line-height at small sizes
- [ ] Works as a static export on GitHub Pages, if that is the target

## Guardrail

Pick **shadcn/ui + one animated library**. Five animated kits on one page is the failure
mode this list is meant to avoid.

## Next step

Inspect the shortlisted pair on a throwaway page first. Do not add a web toolchain to this
repository until that page has been reviewed; the Android release remains the priority.
