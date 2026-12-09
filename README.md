# RISA ICT Related Media Review - Email Template

The weekly "ICT Related Media Review" email sent by RISA PR to all staff: an HTML email template with a separate stylesheet, light and dark mode, and a small browser tool that prepares the send-ready file.

## Files

| File | What it is |
|---|---|
| `media-review-email.html` | The email template, and the only file PR edits. |
| `styles.css` | All colours, fonts, sizes and spacing, plus the mobile and dark mode rules. |
| `prepare-email.html` | Weekly tool: sets the date and builds the send-ready file. Never sent. |
| `HOW-TO-UPDATE.txt` | One-page plain-language guide for PR. |
| `images/` | Logos and banner swirl, in light and dark versions. |

## Weekly update

Full steps for PR are in [HOW-TO-UPDATE.txt](HOW-TO-UPDATE.txt). In short:

1. Copy `media-review-email.html`, search the copy for `[[` and type each headline, source and link between the brackets. The tool removes the brackets and refuses to build while any story still shows its placeholder.
2. Open `prepare-email.html`, pick the week, select the copy and `styles.css`, and download the send-ready file.
3. Send the downloaded file, never the copy itself.

To drop a story, delete everything from its `START STORY NN` comment to its `END STORY NN` comment, then renumber the stories below it.

## Why the prepare tool is needed

- **Email programs ignore linked stylesheets.** The template has no styling of its own, so the tool writes every rule from `styles.css` onto the elements it applies to (inline styles, which classic Outlook handles best). Mobile, dark-mode and Outlook-on-the-web rules cannot be inlined and go in a `<style>` block. Sent without the tool, the email has no design.
- **Email cannot change its own date.** The tool writes the chosen week into the date line.
- **Images need full web addresses.** `images/...` paths only work on your computer. The tool replaces them with the images' address on this GitHub repo (`IMAGE_BASE` in `prepare-email.html`).

## Images

Sizes are fixed so the layout holds even if an image fails to load.

| Image | Files | Desktop | Mobile |
|---|---|---|---|
| RISA logo | `risa-logo-light.png`, `risa-logo-dark.png` | 149 x 50 | 104 x 35 |
| #DigitaleNtigusige logo | `digitale-ntigusige-light.png`, `digitale-ntigusige-dark.png` | 107 x 40 | 80 x 30 |
| Banner swirl | `banner-swirl-light.png`, `banner-swirl-dark.png` | 58 x 114 | 44 x 86 |

To replace an image, keep the file name and proportions, and trim it to the artwork. If the proportions change, update the size in the `<img>` and in `styles.css` (desktop and mobile).

Sent emails load the images from `https://raw.githubusercontent.com/Flaviaa4/media-review-email/main/images/`, so the repo must stay public, and image changes reach emails only once pushed. If the images move to another host, such as a RISA server, change `IMAGE_BASE` in `prepare-email.html`.

The three dark images carry `style="display: none; mso-hide: all;"` so they stay hidden in clients that skip the stylesheet, including classic Outlook.

## Email client support

| Client | Result |
|---|---|
| Apple Mail, iPhone, Android, Outlook for Mac | Full design, including mobile and dark mode |
| Gmail | Full design. In dark mode Gmail applies its own colours. |
| Outlook on the web, new Outlook for Windows | Full design, including our dark-mode colours (`[data-ogsc]` / `[data-ogsb]` rules in `styles.css`) |
| Classic Outlook desktop (Windows) | Light mode only, square number badges instead of circles |

The `<!--[if mso]>` blocks keep classic Outlook at 620px wide and images at their real size. Do not remove them when cleaning up comments.

Editors may warn "Unknown property" on `mso-hide`, `mso-table-lspace` and `mso-table-rspace`. They are Outlook-only and the warnings can be ignored.

## Known limitations

- **Mobile and dark mode** live in the `<style>` block, so a few setups that ignore it (for example the Gmail app with non-Google accounts) show the desktop light version. The design itself still shows, because it is inlined.
- **Fonts:** Arial and Georgia stand in for the brand fonts Inter and Inika, so the email looks slightly different from the Figma.
- **No footer** on purpose. RISA's mail system adds it.
