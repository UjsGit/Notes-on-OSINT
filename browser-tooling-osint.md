# 🌐 Browser Tooling for OSINT

A browser is probably the most frequently used tool during an OSINT
investigation. However, many of its built-in features often go unnoticed.

This section contains useful browser features, extensions, shortcuts
and observations that can come in handy during research.

---

## ▶ Searching Only Within Hyperlinks

Most of us use `Ctrl + F` to search for a particular word on a webpage.

However, Firefox provides another interesting feature called
**Quick Find (Links Only)**.

- Open a webpage in Firefox.
- Click somewhere outside a text input field.
- Press `'` (single quotation mark).
- Enter the keyword you are looking for.

Firefox will search specifically within the text of hyperlinks.

This can be particularly useful when browsing websites containing
hundreds of links, government portals, resource directories and
university websites.

[Read more](https://support.mozilla.org/en-US/kb/search-contents-current-page-text-or-links)

---

## ▶ Viewing Images Loaded on a Webpage

Firefox has a built-in feature that allows you to view media files
loaded on a webpage.

1. Open the webpage in Firefox.
2. Press `Ctrl + I` on Windows.
3. Navigate to the **Media** tab.

You can inspect information such as:

- Image URLs
- Background images
- Image dimensions
- File types
- File sizes

> 💡 **Observation:**  
> Sometimes an image is displayed at a much smaller size than its
> actual dimensions. Checking the image dimensions may help you
> obtain a clearer version for further visual analysis.

[Firefox Page Info](https://support.mozilla.org/en-US/kb/firefox-page-info-window)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/88390050-7954-4d95-9d62-be2794430e36" />
<img height="300" alt="image" src="https://github.com/user-attachments/assets/b4473f30-72e7-49d4-9585-0860e9d1e8bd" />

---

## ▶ Taking Screenshots of Specific Webpage Elements

Instead of taking a screenshot of the entire screen and manually
cropping it, Chrome DevTools allows you to capture an individual
HTML element.

1. Right-click the required webpage element.
2. Click **Inspect**.
3. Locate the selected element in the Elements panel.
4. Right-click the highlighted HTML element.
5. Select **Capture node screenshot**.

Useful for capturing:

- Public announcements
- Individual news articles
- Tables and charts
- Public posts
- Specific sections of a webpage

[Chrome DevTools](https://developer.chrome.com/docs/devtools/dom)

<img height="300" alt="image" src="https://github.com/user-attachments/assets/7936025e-e60d-4898-ad44-c752ededc934" />

<img height="300" alt="Screen Shot 2026-12-21 at 23 17 12" src="https://github.com/user-attachments/assets/9b7c7baa-62a6-48b1-8f34-73f10dcdb2b7" />

---

## ▶ Linking Directly to a Particular Sentence

Ever wanted to share a specific paragraph from a lengthy article
without asking someone to scroll through the entire webpage?

Google Chrome provides a feature called **Copy link to highlight**.

1. Select the required text on a webpage.
2. Right-click the selected text.
3. Select **Copy link to highlight**.
4. Open or share the generated URL.

The browser will attempt to scroll directly to the selected text
and highlight it.

> 💡 **Observation:**  
> Particularly useful when documenting findings, citing lengthy
> articles or referencing specific statements in public reports.

The highlighted link may stop working if the webpage content changes.

[Read more](https://support.google.com/chrome/answer/10256233)

<img height="340" alt="image" src="https://github.com/user-attachments/assets/927d5fbe-627b-4e77-b3e7-e6dea9c77155" />


---

## ▶ Extracting Text from Images & Videos (OCR)

Sometimes useful information is visible inside an image, screenshot
or video but cannot be selected or copied directly.

**[PowerToys Text Extractor](https://learn.microsoft.com/en-us/windows/powertoys/text-extractor)**
is a useful Windows utility for such situations.

After installing PowerToys and enabling Text Extractor:

1. Press `Win + Shift + T`.
2. Select the region containing the required text.
3. The recognized text is copied to the clipboard.

Useful for extracting:

- Text from signboards
- Foreign language text
- Text appearing in paused videos
- Scanned documents
- Product names and labels
- Text embedded within screenshots

> 💡 **Observation:**  
> Extracting a distinctive sentence from a screenshot and searching
> for it within double quotes on Google may help locate the original
> article, webpage or document.

Always manually verify OCR results, especially characters like
`0`, `O`, `1`, `I` and `l`.

<img height="340" alt="image" src="https://github.com/user-attachments/assets/313d67a3-8dce-4cae-9413-2b6a59f9d54b" />


---

## ▶ Preserving Webpages for Future Reference

Webpages can be modified, updated or removed over time.

- **[SingleFile](https://github.com/gildas-lormeau/SingleFile)**

  A browser extension that allows you to save a webpage along
  with many of its resources into a single HTML file.

- **[Wayback Machine](https://web.archive.org/)**

  Useful for checking previously archived versions of public
  webpages and comparing changes over time.

While documenting a webpage, consider recording:

- Original URL
- Page title
- Date and time of access
- Relevant screenshots
- Archived URL, if available

> 💡 **Observation:**  
> A bookmark only saves the address of a webpage. It does not
> preserve the content that was available when you bookmarked it.

Dynamic and interactive content may not be preserved completely.

---

## ▶ Inspect Element & Screenshot Verification

The text and appearance of a webpage can be temporarily modified
locally using browser developer tools.

These changes generally disappear upon refreshing the webpage.

> 💡 **Observation:**  
> A screenshot of a news article, social media post or public
> announcement can be fabricated quite easily.
>
> Whenever possible, verify the original URL, publication date,
> archived versions and independent reporting before accepting
> a screenshot as evidence.

---

## ▶ Useful Browser Extensions

| Extension | Purpose |
|---|---|
| [SingleFile](https://github.com/gildas-lormeau/SingleFile) | Save webpages for offline reference |
| [Search by Image](https://github.com/dessant/search-by-image) | Reverse image searching across multiple engines |
| [InVID-WeVerify](https://weverify.eu/verification-plugin/) | Image and video verification |
| [Wayback Machine](https://web.archive.org/) | Historical webpage research |
| [Firefox Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) | Separate browsing sessions and cookies |

> 💡 **Observation:**  
> Installing too many extensions can introduce additional privacy
> and security risks. Check the requested permissions, developer
> and maintenance history before installing an extension.

---

## ▶ Useful Keyboard Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl + F` | Search within a webpage |
| `Ctrl + Shift + T` | Reopen recently closed tabs |
| `Ctrl + H` | Open browsing history |
| `Ctrl + U` | View page source |
| `Ctrl + L` | Select the address bar |
| `Ctrl + P` | Print or save as PDF |
| `Ctrl + Shift + I` | Open Developer Tools |
| `Ctrl + Shift + C` | Inspect a webpage element |
| `Ctrl + I` | Open Page Info in Firefox on Windows |
| `'` | Search within hyperlinks in Firefox |
| `Win + Shift + T` | Extract text using PowerToys |

Shortcuts may vary depending on the browser and operating system.

---

## ▶ Browser Setup & Research Management

- Maintain a separate browser profile for research.
- Organize bookmarks according to investigation topics.
- Use tab groups to manage multiple sources.
- Compare results across different search engines.
- Review browser permissions and installed extensions periodically.
- Record important findings along with their original source URLs.
- Remember that Incognito mode does not guarantee anonymity.

---

