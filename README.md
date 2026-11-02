# RISA ICT Related Media Review - Email Template

The weekly "ICT Related Media Review" email sent by RISA PR to all staff. It is a plain HTML email template with light and dark mode, plus a small browser tool that sets the week's date and prepares the file for sending.

## Files

| File | What it is |
|---|---|
| `media-review-email.html` | The email template. Holds the 15 story rows. |
| `styles.css` | Mobile and dark mode styles for the email. |
| `prepare-email.html` | Weekly tool: sets the date and builds the send-ready copy. Never sent. |
| `images/` | Logos and banner graphic, in light and dark versions. |
| `images/originals/` | Uncropped or unrotated source images. Not used by the email. |

## Weekly workflow

1. **Make a copy of `media-review-email.html` and edit it.** For each story row, replace:
   - the headline (`Add content` in `class="headline"`)
   - the source (`Source: Add content` in `class="source"`)
   - the link (`href="#"` on "Read article")
2. **Open `prepare-email.html`** in Chrome or Edge.
3. **Pick the week** on the calendar. "To" fills in as 7 days after "From".
4. **Select both files**: your edited `media-review-email.html` and `styles.css` (hold Ctrl).
5. **Enter the image web address** (the online folder where `images/` is hosted), if you have it.
6. **Click "Download send-ready email".** The downloaded file, for example `media-review-email-2026-10-26.html`, is the one to send.

Opening `media-review-email.html` directly always shows the placeholder date (7 - 14 September 2026). The real date only appears in the downloaded copy.

### Fewer than 15 stories

Each row starts at a `<!-- STORY NN -->` comment (row 01 starts at `<!-- ARTICLES -->`) and ends at the matching `</tr>`. Delete unused rows from the bottom. The numbers in the circles are typed by hand, so check them if you remove a row from the middle.

## Why the tool is needed

- **Email cannot change its own date.** Email clients block scripts, so the date is fixed when the email is sent.
- **Gmail and Outlook ignore linked stylesheets.** The tool copies `styles.css` into the email. Without it, mobile and dark mode will not work.
- **Images need full web addresses.** `images/...` paths only work on your computer. The tool replaces them when you give it the hosted address. The images must be uploaded to that address first.

## Images

All images keep fixed sizes, so the layout holds even if an image fails to load.

| Image | Files | Desktop | Mobile |
|---|---|---|---|
| RISA logo | `risa-logo-light.png`, `risa-logo-dark.png` | 149 x 50 | 104 x 35 |
| #DigitaleNtigusige logo | `digitale-ntigusige-light.png`, `digitale-ntigusige-dark.png` | 107 x 40 | 80 x 30 |
| Banner swirl | `banner-swirl-light.png`, `banner-swirl-dark.png` | 58 x 114 | 44 x 86 |

To replace an image, keep the same file name and proportions, and trim it to the artwork (no empty page around it). If the proportions change, update the sizes in `media-review-email.html` and the mobile sizes in `styles.css`.

## Testing

Open the downloaded copy in a browser:

- **Mobile:** narrow the window below 480px, or use DevTools device mode.
- **Dark mode:** DevTools > More tools > Rendering > "Emulate CSS media feature prefers-color-scheme" > dark.

Send a test to yourself before sending to all staff, and check it in Outlook and on a phone.

## Outlook

| Version | Result |
|---|---|
| Outlook on the web, new Outlook for Windows | Full design, including dark mode |
| Outlook for Mac, iPhone, Android | Full design, including mobile and dark mode |
| Classic Outlook desktop (Windows) | Light mode only, square number badges instead of circles |

The template contains Outlook-only code that **must not be removed**, even when cleaning up comments:

- Comments starting with `<!--[if mso]>` or `<!--[if !mso]>`, and the closing `<!--<![endif]-->`. They keep the email 620px wide in classic Outlook and stop the dark-mode images from showing there. A note at the top of the file says the same.
- `mso-hide:all` on the dark images. It is Outlook-only CSS, so editors may warn "Unknown property" on it and on `mso-table-lspace`, `mso-table-rspace` and `supported-color-schemes`. These warnings are expected and can be ignored.

Outlook blocks images until the reader clicks "Download pictures". The fixed image sizes keep the layout in place until then.

## Known limitations

- **Fonts** are Arial and Georgia, as email-safe stand-ins for the brand fonts Inter and Inika, so the email looks slightly different from the Figma.
- **No footer** is included on purpose. RISA's mail system adds it.
