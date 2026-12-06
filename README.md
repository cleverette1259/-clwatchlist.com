CL Vault


A single-file, browser-based bookmark manager with a heavily customizable interface. No build step, no framework, no server. Everything is stored locally in your browser.

Getting Started

Download index.html (or whatever you named the file).
Open it in any modern browser.
On first launch, create an access key (or turn the lock off from the ⋮ menu).
Paste a URL into the right panel and click Add to Vault.
Features
Bookmarks
Add links by URL: paste a link and CL Vault fetches the page title and thumbnail via the Microlink API. If that fails, the URL is used as the label.
URL validation: only http(s) links are accepted. A missing protocol is added automatically.
Card grid: each link is a card with a title, a 16:9 thumbnail, and a LAUNCH button that opens the site in a new tab (noopener,noreferrer).
Card menu (⋮): Rename, Set Picture, Remove Picture, Move To (folder), and Delete.
Custom card pictures: upload your own image. It is center-cropped to 480×270 and stored with the card as a JPEG, so it travels with exports.
Placeholder fallback: broken or missing thumbnails fall back to a generated placeholder.
Folders
Create, rename, and delete folders. Deleting a folder moves its links back to the main grid.
Collapsible folders in the right panel, with open/closed state remembered.
Move cards with the Move To submenu or Remove Folder.
Drag and drop cards into folders, out of folders, and back onto the main area.
A NEW badge marks the most recently moved link in a folder for 5 hours.
Older name-keyed folders are migrated to id-keyed folders automatically.
Security
Password lock with first-run setup and confirmation.
Access keys are stored as a SHA-256 hash. Older plaintext keys are upgraded after a successful unlock.
Turning the lock off or changing the key requires the current key.
All user data is HTML-escaped, and dynamic content uses delegated event handlers instead of inline handlers.
Export and Import
Export picker: choose individual cards or whole folders, with Select all / Select none, a live count, and support for empty folders.
Exports are JSON files named cl-vault-YYYY-MM-DD.json.
Import validates the file, merges folders by name (case-insensitive), skips duplicate or invalid links, and shows a confirmation summary. Your existing vault is kept.
Appearance
Light / dark mode switch.
Per-mode presets: each mode remembers its own accent color, text color, Color Match setting, font, text size, and panel transparency.
Accent color: hue slider plus a custom color picker.
Color Match (CM): automatically sets the text color to the opposite of the accent.
Text color picker and text size slider (75–150%).
Fonts: five presets plus any Google Font by name.
Panel transparency: slider and presets, applied to the left bar, right panel, or both.
Backgrounds
Separate day and night backgrounds that switch with the theme.
Image or video backgrounds (videos autoplay, muted, and loop).
A separate background for the lock screen.
Media is stored in IndexedDB, so large files don't hit the localStorage limit.
Customizable Toolbar
Drag the BG buttons between the left bar and the ⋮ menu.
The left bar turns transparent when no tools are left on it.
Data and Privacy
Links, folders, settings, and the hashed access key live in your browser's localStorage. Background media lives in IndexedDB.
Clearing site data for the page will erase your vault, so use Export to back up.
The access key protects the interface only. It is not encryption, and anyone with access to your browser profile can read the stored data.
External requests are limited to two optional services:
Microlink (api.microlink.io) for page titles and thumbnails when adding a link.
Google Fonts when you choose a custom font.
Tech

Plain HTML, CSS, and JavaScript in one file. No dependencies.




<img width="1919" height="934" alt="image" src="https://github.com/user-attachments/assets/87ae4727-baeb-4ef6-a906-e94fd716f7a8" />
