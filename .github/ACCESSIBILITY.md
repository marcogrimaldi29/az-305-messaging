# Accessibility

I want everyone preparing for AZ-305 to be able to read and get around these notes, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. I've checked the site against it myself, as described under [Latest Check](#-latest-check). It hasn't been audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to main content** link comes first on every page. Wide tables, code blocks and diagrams that scroll sideways can take keyboard focus and are named after their section, so you can scroll them with the arrow keys.
- **Search:** the arrow keys move through the results, and a screen reader announces the one you're on and how many results there are. **Enter** opens the selected result, **Esc** clears the search, and **Tab** moves on without stepping through every result.
- **Screen readers:**
  - Each page declares its language and uses landmarks for the header, navigation, main content and footer.
  - The sidebar marks the page you're on, and the menu button says whether the navigation is open.
  - The previous and next page links sit in a labelled navigation region.
  - Icon-only buttons, such as **Copy code to clipboard**, have text labels.
  - Headings follow in order without skipping levels.
- **Images and diagrams:** every image has alt text. Each diagram sits in a figure with a caption that sums up what it shows, and a screen reader announces that caption as the diagram's name. Diagram labels don't shrink below about 12 pixels: a wide diagram scrolls sideways instead. If JavaScript is off, you see the diagram's text definition instead.
- **Colour and contrast:** all text, including code highlighting and diagram labels, meets the WCAG AA contrast ratio of 4.5:1. Diagram lines and focus outlines reach at least 3:1. Links in running text are underlined and highlighted figures are bold, so colour is never the only signal.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways, and the sidebar folds into a menu.
- **Print:** printing drops the sidebar, the header and the page navigation buttons and keeps the notes.

## 🔍 Latest Check

**December 10, 2026.** I checked all seven pages with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules. I loaded each page fresh at desktop width (1,280 pixels) and at 320 pixels and waited for every diagram to draw before scanning. The site has a single dark theme, so there was only one theme to check. I also ran axe with the search results open at both widths, with a result selected from the keyboard, and with the navigation menu open at 320 pixels.

Axe can't measure text on gradients or inside diagrams, and lists it as "needs review", so I measured that text myself:

- the **Start Studying** button at widths from 320 to 1,600 pixels
- the highlighted sidebar link
- the numbers in numbered lists
- every diagram's labels and lines
- the search results
- the footer buttons

By hand, I checked:

- tabbing forwards and backwards from the top of a page, and that nothing invisible takes focus
- the focus indicator on every control, including the search box
- reflow at 320 pixels
- keyboard scrolling of everything that scrolls sideways
- table and diagram markup, alt text and heading levels

The first pass found these WCAG failures:

- **Contrast (1.4.3):** the **Start Studying** button had orange text on blue, at 2.9:1 to 3.6:1, and the page names in search results were at 2.4:1
- **Non-text contrast (1.4.11):** diagram lines and arrowheads were at 1.2:1 against the page
- **Resize text (1.4.4):** diagrams shrank to fit the screen, so their labels were about 3 pixels tall at 320 pixels wide
- **Non-text content (1.1.1):** diagrams had no caption and no accessible name
- **Name, role and value (4.1.2):** selecting a search result with the arrow keys wasn't passed on to screen readers
- **Status messages (4.1.3):** the number of search results wasn't announced

It also found best-practice issues:

- the sidebar didn't mark the current page
- code blocks could take focus without a name

All of them were fixed. A re-check of the same pages, widths and states found no violations, and every measured text now reaches at least 4.5:1. One "needs review" item remains by design. The search results box scrolls but doesn't take focus itself, because the arrow keys move through the results and scroll it.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Dark theme only.** There's no light theme, and the site doesn't follow your operating system's light or dark setting.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in the text around it, but it can't follow the diagram box by box.
- **Wide tables and diagrams scroll sideways** on narrow screens rather than shrinking. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-305-messaging/issues/new?template=ISSUE_TEMPLATE.md), choose **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-305 Messaging Deep Dive"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-305-messaging/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 10, 2026.*
