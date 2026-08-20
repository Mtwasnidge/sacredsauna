# Asset manifest

Assets from the Zephyr mockup asset pack, organized by brand. All files are
PNG. Icons and logo/wordmark crops have transparent backgrounds.

Icons and logo marks were **trimmed of transparent padding** (with a small
uniform margin re-added) so each renders centered regardless of how it was
cropped from the flattened mockup. Photographic images (`images/`) were left
untouched.

## Where each asset is used

### `assets/<brand>/logos_wordmarks/`
| File | Used as |
|------|---------|
| `wind_mark.png` | Logo glyph in top bar + footer (whitened on dark) |
| `wordmark_zephyr_*.png` | Not referenced — wordmarks are rendered as styled text for crispness; kept for reference |
| `logo_lockup_parent_line.png` | Not referenced; kept for reference |

### `assets/<brand>/images/`
| File | Used as |
|------|---------|
| `hero_*_clean_visible_crop.png` | Full-bleed hero background |
| `program_*` / `service_*` | Thumbnail on the right edge of each service/program card |
| `experience_*` (sailing) | Experience carousel tiles |
| `project_*` (construction) | Featured Projects carousel tiles |
| `founder_portrait.png` | Portrait in the About section |

### `assets/<brand>/icons/`
| File | Used as |
|------|---------|
| `program_*` / `service_*` | Card icons |
| `value_*` | Purpose-band value icons (whitened on dark) |
| `about_*` | About-section feature icons |
| `location_pin.png` | Hero location tag (whitened) |
| `responsibility_badge.png` | Circular badge overlapping the hero |
| `social_instagram / social_facebook / social_email` | Footer social links (whitened) |

## Replacing assets

Filenames and paths are stable — to swap in updated artwork, replace the
file at the same path and the pages pick it up with no code change. If you
substitute an SVG, update the corresponding `src="...png"` reference in the
HTML.
