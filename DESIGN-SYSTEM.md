# ATELIER NŌR — design system

## Brand premise
A fictional premium essentials label for underwear and socks. The brand is quiet, tactile and precise: less visual noise, more attention to fit, fabric and everyday use.

## Audience and page type
- Page type: product / direct-to-consumer e-commerce.
- Audience: adults who prefer restrained design and comfortable daily basics.
- Primary action: browse the collection and add an item to the demo bag.
- Voice: concise, calm, specific. Avoid luxury clichés and exaggerated claims.

## Art direction
- Editorial fashion photography, warm stone, natural side light, tactile fabric.
- Product photography appears large and clean, never inside ornamental rounded cards.
- Composition alternates: full-bleed hero, restrained product grid, split brand-story panel, dark typographic pause, three-column detail section.
- No gradients as decoration, no glass cards, no emoji icons, no generic dashboard patterns.

## Token architecture
### Primitive → semantic → component
| Layer | Token | Value / role |
|---|---|---|
| Primitive | `--ink-950` | `#191916`, deepest ink |
| Primitive | `--paper-50` | `#fbfaf7`, main canvas |
| Primitive | `--paper-100` | `#f3f0e9`, warm secondary surface |
| Primitive | `--paper-200` | `#e7e2d8`, image / soft surface |
| Primitive | `--olive-700` | `#55584b`, restrained accent |
| Semantic | body background | `var(--paper-50)` |
| Semantic | primary text | `var(--ink-950)` |
| Semantic | muted text | `var(--ink-600)` |
| Semantic | borders | `var(--line)` |
| Component | button background | `var(--ink-950)` |
| Component | button foreground | `var(--paper-50)` |
| Component | product image ground | `var(--paper-100)` |

## Typography
- Display: Playfair Display, regular / italic, editorial headlines.
- Interface and body: Manrope, 400–700.
- Eyebrows: 9–10px, uppercase, tracking 0.13–0.19em.
- Body copy: 12–15px, line-height 1.6–1.9.

## Layout and spacing
- Max content width: 1600px.
- Horizontal gutter: clamp(22px, 5.2vw, 84px).
- Spacing rhythm: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 80 / 96px.
- Desktop collection: 4 columns; tablet/mobile: 2 columns.
- Mobile-first adaptations at 760px and 390px.

## Interaction specs
- Primary buttons: 52px desktop / 49px mobile minimum height, 2px lift on hover, pressed state on click.
- Favorite control: 42px target, explicit accessible label and pressed state.
- Mobile tap targets: at least 44px.
- Cart drawer and size dialog: Escape to close, aria-modal / aria-hidden states, focus moved to the active surface.
- Reduced-motion preference disables reveal and entrance motion.

## Responsive QA targets
1440px, 1024px, 768px and 390px. Check no horizontal overflow, balanced headline wraps, product grid, drawer width, nav collapse and button reachability.

## Prototype disclosure
Prices, policies and brand details are illustrative. Cart, checkout and newsletter are client-side demo interactions only; there is no payment, order, inventory or email backend.
