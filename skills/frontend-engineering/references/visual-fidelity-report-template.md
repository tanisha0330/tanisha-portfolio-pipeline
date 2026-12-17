# Visual Fidelity Report: <Client Name>

Both the reference preview and the implementation were screenshotted live via Playwright at the same viewport width — this is a real comparison, not a memory check.

## <Page Name>
| Viewport | Reference screenshot | Implementation screenshot | Discrepancies found | Fix applied | Re-verified? |
|---|---|---|---|---|---|
| Desktop | `screenshots/<page>/desktop/reference.png` | `screenshots/<page>/desktop/implementation.png` | | | |
| Tablet | `screenshots/<page>/tablet/reference.png` | `screenshots/<page>/tablet/implementation.png` | | | |
| Mobile | `screenshots/<page>/mobile/reference.png` | `screenshots/<page>/mobile/implementation.png` | | | |

Discrepancy categories to check: container widths, section heights, typography, text wrapping, alignment, spacing, image cropping, backgrounds, component sizes, visual hierarchy, responsive behaviour. Note major composition errors separately from minor pixel differences — fix majors first.

(Repeat per page. If a reference preview wasn't available for a page, write "No reference preview available — comparison not possible for this page" rather than comparing against memory or skipping silently.)

## Summary
Overall fidelity assessment and any pages where parity was not fully achieved, with reasons.
