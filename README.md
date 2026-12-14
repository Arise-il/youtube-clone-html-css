# YouTube homepage clone

A responsive YouTube homepage built with HTML and CSS. The project uses native HTML controls for menus and selections, CSS Grid for the video feed, and CSS custom properties for light and dark themes.

![Desktop homepage with the sidebar, category bar, video grid, and Shorts section](docs/home.png)

## Run locally

Open [YouTube_Clone.html](YouTube_Clone.html) in a recent browser. No installation, build step, or JavaScript is required. The page uses local images and falls back to a system font when Google Fonts is unavailable.

## Explore the interface

- Select the menu icon to collapse the desktop sidebar or open the full navigation on smaller screens.
- Open the profile menu and select **Dark mode** to switch themes.
- Choose **Shorts** to jump to the horizontally scrolling portrait cards.
- Press **Tab** at the top of the page to reveal **Skip to videos**. Press **Escape** to dismiss an open header popover.
- Resize the window to see the sidebar change into a compact navigation rail and then a bottom bar.

### Mobile view in dark mode

<img src="docs/mobile-dark.png" width="300" alt="Dark mobile homepage with a single-column video feed and bottom navigation">

## Scope

This is an interface exercise. Some links open YouTube directly. Search and category selection do not change the feed. Watch Later and Queue show selected states without saving anything to an account. The page uses sample notifications, watch progress, and video metadata. Theme preferences are not stored by the application.

## Project files

| Location | Contents |
| --- | --- |
| `YouTube_Clone.html` | Page structure, video cards, and native controls |
| `css/base.css`, `css/theme.css` | Shared styles and dark mode |
| `css/header/` | Header, search field, and popovers |
| `css/sidebar.css`, `css/categories.css` | Responsive navigation and category controls |
| `css/main.css`, `css/shorts.css` | Video grid, thumbnail actions, and Shorts |
| `icons/`, `profile pictures/`, `thumbnail/` | Local images and icons |
