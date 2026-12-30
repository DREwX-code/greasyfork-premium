# Changelog

All notable changes to GreasyFork Premium will be documented in this file.

The format is based on Keep a Changelog and this project follows Semantic Versioning.

---

## [1.4.3] - 2026-12-30

### Added

- Frost, a seasonal snowfall effect with natural movement, subtle wind variations, and interactive snow accumulation
- Mouse and touch interactions with falling and accumulated snow
- Automatic seasonal activation from December 1 to January 15, with a dedicated theme menu toggle and persistent preferences
- Nepali language support across the interface

### Improved

- Stricter installation URL validation and internal navigation checks
- Safer local JavaScript syntax analysis using Acorn instead of dynamic code compilation
- Sidebar scrolling, touch gestures, and layout stability on mobile
- Theme consistency and rating contrast across Classic, Full Dark, and Chalkboard
- Accessibility and translations across supported languages

### Fixed

- Compatibility with Greasy Fork’s new sign-out forms across desktop navigation, mobile navigation, and the user control panel
- Dynamic CSS selector handling in editor controls
- Script action button sizing and positioning across display densities
- Overlapping script detail and sidebar controls on mobile
- Unwanted horizontal spacing and overflow on smaller screens

---

## [1.4.2] - 2026-11-28

### Added

- Source search with optional case matching and whole-line highlighting
- Adjustable code font size and in-page switching between published versions
- Source copying, downloads with a choice of file extension, and ZIP export of any or all available versions
- Local JavaScript syntax checks and an overview of declared permissions and dependencies
- Author previews with bios, badges, script counts, install statistics, and shortcuts for messaging and reporting
- Independent display formats for creation and update dates, including full dates with or without the time
- Lightbox controls to download an image, copy its link, or copy the image where browser clipboard support allows

### Improved

- Softer header shadows and subtler script action buttons across Classic, Full Dark, and Chalkboard
- Better table contrast in Full Dark and Chalkboard, plus clearer notes and light-mode pagination in Chalkboard
- Icon-only installation control on script cards that opens userscript installation links in a new tab
- Script icons in the favorites editor and tighter spacing between Notes and Favorites on mobile

### Fixed

- Horizontal overflow caused by the mobile sidebar toggle and code toolbar menus
- Script details close button drifting while scrolling
- Misaligned notification count badge

---

## [1.4.1] - 2026-10-11

### Added

- Configurable wide layout up to 97% width
- Scope menu to apply the wide layout to script pages or all content pages
- Optional header inclusion for the wide layout

### Fixed

- Navigation submenu background when signed out
- Delayed submenu background while the Favorites shortcut loads
- Missing Chalkboard styles across multiple buttons and interface elements

---

## [1.4.0] - 2026-09-13

### Added

- Script permissions viewer
- Swipe gestures to open and close the mobile sidebar
- Profile control panel icons and a saved list/grid preference
- Dependency warning with issue-report links, copyable diagnostics, and temporary or permanent dismissal
- Editor toolbar translations across all 47 supported languages, including inserted text
- Loading safeguard that removes the loading mask after four seconds

### Fixed

- Installation URL selection to match the current script
- False library detection caused by title-based heuristics
- Mobile sidebar positioning and scroll jumps during interactions
- Install button overlaps, with an icon-only fallback when needed

### Improved

- Handling of missing theme libraries and syntax highlighting to keep the site usable
- Mobile sidebar interactions, preserving vertical scrolling and clearing control focus after touch input
- Mobile navigation, list spacing, and Notes/Favorites alignment
- Account name and email fields that adapt their width to their content
- Theme resolution and UI initialization
- Updated dependencies for all three themes

---

## [1.3.0] - 2026-08-29

### Added

* Full Dark and Chalkboard theme styles, with light and dark variants for Chalkboard
* Theme style menu with Classic, Full Dark, and Chalkboard options
* Favorites shortcut in the desktop “More” menu and mobile navigation
* Interface translations for 19 additional languages

### Improved

* Reduced main userscript size by moving theme styles into dedicated libraries
* Mobile navigation and theme selector responsiveness
* Syntax highlighting loading and visual consistency

---

## [1.2.2] - 2026-07-29

### Added

* Localized Compact, Comfortable, and Detailed density modes across script lists, profiles, and favorites

### Improved

* Card spacing and statistics alignment
* Action visibility and icon sizing
* Theme-aware scrollbar styling

---

## [1.2.1] - 2026-07-01

### Added

* Personal notes attached to scripts with autosave support
* Automatic light/dark theme switching based on the operating system theme
* Redesigned theme selector with Light, System, and Dark modes

### Improved

* Unread discussion visibility
* Pagy pagination styling
* Script card and script page action layouts
* Sidebar option wrapping for long website names
* Overall spacing, alignment, and visual consistency

### Fixed

* Profile website links overflowing outside their container

---

## [1.2.0] - 2026-06-17

### Added

* Sleazy Fork support
* Script details directly inside script cards
* Modern editor toolbar for comments and discussions
* Lightbox support for standalone content images
* Collapsible sidebar groups with saved state
* Sidebar navigation buttons for jumping to the top or bottom
* Improved mobile layout for script information and search menu

### Improved

* Complete theme system redesign with separate light and dark themes
* Smoother theme transitions
* Statistics chart recoloring with Chart.js retry hooks
* Favorites system reliability and validation
* Desktop and mobile sidebar behavior
* Lightbox interface, navigation, zoom, and touch interactions
* Additional-info extraction and sanitization
* Safari compatibility for statistics and ratings display

### Fixed

* Favorites filtering when using URLs containing `language=all` and `set` parameters
* Potential favorites overwrite caused by empty cache states
* False "favorite added" messages when the server did not confirm the action
* Favorite actions no longer displayed on library scripts
* Overly broad global styles affecting unrelated elements
* Various mobile display inconsistencies

---

## [1.1.2] - 2026-04-26

### Added

* Sync token mechanism to ignore stale asynchronous responses
* Pending overrides to preserve optimistic UI state during updates

### Improved

* Favorites synchronization logic to prevent outdated data from overriding recent actions
* Favorite state consistency across mobile and desktop environments

### Fixed

* Favorite star resetting after activation on iPhone Safari with Userscripts
* Race condition between optimistic UI updates and asynchronous synchronization

---

## [1.1.1] - 2026-04-17

### Added

* Script translations

### Improved

* Code rendering in script editing
* Theme rendering on the sign-in page
* Text input backgrounds in editing forms

### Fixed

* Moderator logs column headers display

---

## [1.1.0] - 2026-04-05

### Added

* One-click favorites system directly on script cards
* Redesigned favorites management
* Direct install button for quick script installation

### Improved

* Faster navigation and smoother browsing experience

### Fixed

* Moderator logs table overflow by adding horizontal scrolling

---

## [1.0.1] - 2026-03-29

### Added

* Korean language support
* Turkish language support
* Polish language support
* Dutch language support
* Swedish language support
* Romanian language support
* Vietnamese language support
* Indonesian language support
* Malay language support
* Thai language support
* Quick access buttons (Settings and Script Edit)
* Theme switcher

### Improved

* Mobile interface organization and usability
* Mobile layout spacing

### Fixed

* Flash of unstyled content (FOUC) on desktop during page load

---

## [1.0.0] - 2026-01-17

### Added

* Initial release of GreasyFork Premium
* Modernized Greasy Fork interface
* Theme support
* Productivity-focused enhancements
* User experience improvements

