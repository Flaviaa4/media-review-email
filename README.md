# RISA ICT Related Media Review - Email Tool

The weekly "ICT Related Media Review" email that RISA PR sends to all staff. PR prepares it in one web page: pick the week, add the stories, check the preview, click **Copy email**, and paste it into a new message. No files to edit, nothing to download.

## Files

| File | What it is |
|---|---|
| `prepare-email.html` | The tool PR uses each week. It holds the form, the live preview, the email builder and the settings. |
| `styles.css` | Styles for the tool's page (the section that starts with `.prep-page`), plus the styles of the reference template. |
| `media-review-email.html` | Reference copy of the email design. The tool does not read it (see "Changing the design"). |
| `images/` | Logos and banner swirl, in light and dark versions. |

## Weekly steps for PR

1. Open `prepare-email.html` in Chrome or Edge (double-clicking the file is fine).
2. **Pick the week.** Choose the "From" date. "To" is set 7 days later, and the banner date updates on its own.
3. **Add the stories.** For each story, fill in the **Headline**, **Source** and **Link**.
   - Pasting the link fills in the source from the website address. Check it, and correct it if needed.
   - Type or paste the headline yourself (see "Known limitations").
   - A new story box appears once the current one is complete, up to 15. **Remove** deletes a box and renumbers the rest. Empty boxes are ignored.
4. **Check the preview** on the right. It updates as you type.
5. Click **Copy email**. If a story is missing something, the page says which one and takes you to it. The button shows **Copied** when it worked.
6. In Zimbra, open a new message in HTML mode and paste into the body. Click every "Read article" link before sending.

**Start over** clears all stories (it asks first). The week is kept.

## Settings

At the top of the script in `prepare-email.html`, in the block marked `SETTINGS`:

| Setting | What it does |
|---|---|
| `IMAGE_FOLDER`, `IMAGES` | Web addresses of the images (see "Images"). |
| `MAX_STORIES` | The most stories one email can hold (15). |
| `SOURCE_NAMES` | Website address to source name, for example `newtimes.co.rw` to "The New Times". Add a line for each new news site. Unknown sites get a name made from the address (`example-news.com` becomes "Example News"). |
| `LOOKUP_SERVICES` | Services used to try to read the headline from a link. Currently not working (see "Known limitations"). |

## How the email is built

The function `buildEmailHtml` in `prepare-email.html` builds the email. The preview and the copied email both come from it, so they always match.

Zimbra's editor removes style blocks and CSS classes in many cases, so:

- Every style that matters is written directly on each element (inline styles), in a table layout.
- The email is 620px wide and shrinks to fit narrow screens.
- One optional `<style>` block at the top adds smaller sizes for phones and the dark-mode colours. If an email program removes it, the light desktop version still shows correctly.
- Everything typed into the form is escaped, so characters such as `<`, `&` and quotes appear as text.
- There is no footer on purpose: Zimbra adds RISA's footer.

## Changing the design

The design of the email PR sends lives in `buildEmailHtml` in `prepare-email.html`. Changing `media-review-email.html` or the email part of `styles.css` does **not** change the copied email. A page opened from a file on the computer cannot read other files, so the tool cannot use the template file. Make design changes in `buildEmailHtml`. If you want the reference copy to stay accurate, update `media-review-email.html` too.

## Images

| Image | Files | Desktop | Phone |
|---|---|---|---|
| RISA logo | `risa-logo-light.png`, `risa-logo-dark.png` | 149 x 50 | 104 x 35 |
| #DigitaleNtigusige logo | `digitale-ntigusige-light.png`, `digitale-ntigusige-dark.png` | 107 x 40 | 80 x 30 |
| Banner swirl | `banner-swirl-light.png`, `banner-swirl-dark.png` | 58 x 114 | 44 x 86 |

A pasted email cannot use pictures stored on the computer, so the images load from this GitHub repo: `https://raw.githubusercontent.com/Flaviaa4/media-review-email/main/images/` (`IMAGE_FOLDER`).

- The repo must stay public, and a changed image reaches emails only once it is pushed.
- The light images must have a see-through (transparent) background. Some phones darken the email's colours but cannot change pictures, and they often remove the dark-mode swap. With a solid background, the image then shows as a bright box. The originals with solid backgrounds are kept in `images/originals/` (not uploaded).
- To replace an image, keep the file name and proportions. If the proportions change, update its size in `buildEmailHtml` (desktop) and in the optional style block (phone).
- To host the images elsewhere, such as on a RISA server, change `IMAGE_FOLDER`.

## Known limitations

- **Headlines are not filled in automatically.** The free services in `LOOKUP_SERVICES` no longer work (one is down, one now needs a paid key), and The New Times and IGIHE block automated readers with a bot check. The page tells PR to type the headline, and the message disappears once she does. The only fix worth trying is a small lookup service hosted by RISA IT, tested first against New Times and IGIHE links. Switching to it means changing only `LOOKUP_SERVICES`.
- **Privacy:** while `LOOKUP_SERVICES` is set, pasted links are sent to those outside services. They are public news links.
- **Phone sizes and dark mode** depend on the email program keeping the optional style block. Zimbra may remove it when pasting. The preview always shows the light desktop version.
- **The Zimbra paste is not tested yet.** Paste a test email in HTML mode and check the colours, circles, spacing, images and links, on a computer and on a phone.
- **Fonts:** Arial and Georgia stand in for the brand fonts Inter and Inika, so the email looks slightly different from the Figma design.
- **Contrast:** the source text and the "Read article" link are lighter than the usual readability guideline. They were kept as designed.
