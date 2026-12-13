# re/Frame Film Institute Website

A responsive, accessible static website for re/Frame Film Institute (formerly Hazard Film Project).

## Brand
Colors come straight from the aperture logo:

| Role | Hex |
| --- | --- |
| Cream (background) | `#F7F4EE` |
| Plum (text, dark sections, hexagon) | `#3E2541` |
| Rose (blade) | `#C77D8E` |
| Rose slash (wordmark) | `#B56479` |
| Tan (blade) | `#CDAE7E` |
| Teal (blade) | `#5FB89F` |

Type is Arimo, a free Arial/Helvetica-style typeface that matches the wordmark. Headlines repeat the logo's pattern of an italic regular word followed by a bold word ("*re*/**Frame**").

## Files
- `index.html`: home page
- `about.html`: about page (mission, vision, purpose, what we do, grants, team)
- `styles.css`, `script.js`
- `assets/reframe-mark.svg`: aperture mark as a vector, with transparent gaps so it works on light and dark backgrounds
- `assets/reframe-mark.png`, `assets/reframe-logo.webp`: the original logo files we were given

## Preview
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Before production launch
1. Confirm the contact email and phone (they still use the old `hazardfilmproject@gmail.com` address).
2. Replace the generic PayPal and Google Docs links with the organization's exact URLs.
3. Re-link the press items once their new or archived URLs are confirmed.
4. Confirm that the films, leadership, board, and grant program carried over from the old site are still current.
5. Replace the placeholder visuals with approved film stills and leadership portraits.
6. Connect the contact form to a secure form service.
