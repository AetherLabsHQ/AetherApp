# Changelog

All notable Aether releases are documented here. The public release repository receives a copy of this file without the closed-source application code.

## [0.1.6] - 2026-12-06

- **Aether accounts.** Create an account or sign in through your browser during onboarding or from Settings → Accounts. Account details and sign-out are available in the app.
- Accounts are optional. Your vaults remain local and accessible offline; account credentials are stored securely outside the vault.
- Fixed an editor crash that could occur when switching pages or tabs while the editor view was being remounted.

## [0.1.5] - 2026-12-04

Aether 0.1.5 brings more ways to edit Flows, work with text, and preview content without leaving your current view.

- **Flows.** Change the content type of a node while keeping its children in place. Edit shared tags, properties, and notes for selected nodes, and navigate larger Flows with improved scrolling and connectors.
- **Text and media.** Text cards show formatted content in databases. Add audio, video, and PDFs from the database Add menu, and open files and documents in updated preview overlays.
- **Search and keyboard navigation.** Find text within a document. Use Space to preview selected database content and Shift+Space to start reordering cards, rows, tabs, and sidebar pins. Arrow keys move the item, Space drops it, and Escape cancels.
- **Duplicate by dragging.** Hold Option while dragging a database card or document block to copy it. Copied notes and connections can be edited independently.
- **Vault integrity.** Re-adding a link from Trash preserves its notes and tags. You can permanently delete a Flow and a database it references in the same operation.

## [0.1.4] - 2026-11-27

Aether 0.1.4 makes it easier to return to your work and organize content across a vault.

- **Vault homepage.** Aether resumes your last open page or database. Choose a fallback in Settings. New installs open with a Main Vault and a Getting started page.
- **Drag and drop.** Drop content onto pages, databases, folders, and Trash. Reordering a sorted database can switch to custom order while preserving the rest of the order.
- **Trash.** Search in list or gallery view, restore or delete a selection, and get a warning when references block deletion.
- **Text snippets.** Converting a snippet to a page uses its first line as the title and keeps the rest in the document.
- **Interface.** Updated breadcrumbs, menus, and selection controls, with sidebar unpinning and direct close controls on audio and video previews. Keyboard reordering keeps items clear of Trash.

## [0.1.3] - 2026-11-25

A larger update with new ways to capture quick notes, organize your vault, and connect your ideas.

### Added

- **Flows:** Arrange pages and text in a visual tree. Add existing content, drag nodes to reorganize branches, collapse sections, and focus on a subtree. Customize the layout with groups and labels.
- **Text:** Capture small notes in a compact editor with Markdown formatting, tags, and a choice of destination. Preview text without leaving your current view, or open it in a dedicated view. Convert text into a page when you need more room.
- **Folders:** Organize pages and databases without duplicating their content. Drag items into folders from the sidebar and other views.
- **Kanban databases:** Organize database items into columns, alongside gallery and table layouts.
- **Audio and video assets:** Store recordings and videos in your vault, add them to databases, and play them in the app using native playback with seeking. Video thumbnails are generated locally with WebKit. Audio waveforms use cached summaries generated with bounded memory, also shown as audio thumbnails.
- **PDF support:** Upload PDFs, drop or paste them into databases, and read them in the app. First-page thumbnails make documents easier to recognize.
- **Add link previews:** Paste a URL to preview its title, image, and description before adding it to your vault or a database.
- **Multiple-file uploads:** Add supported images, PDFs, audio, and video with drag and drop and individual progress indicators.
- **Connections:** Link pages, blocks, databases, images, and web links. Connections appear from either end and follow the content as it changes.
- **Dark mode:** Follow your system appearance or choose light or dark mode in Settings.
- Content tabs for navigating open items.
- Page cover images and custom database item previews.
- Bulk editing tools and vault-wide tag renaming, merging, and removal.

### Improved

- **Database editing:** Edit properties directly in cards and tables, create select options from cells, reorder columns, resize widths, and customize wrapping and visibility.
- **Property conversion:** Change property types while carrying over compatible values. Conversion uses best effort; values that cannot fit the new type become unassigned.
- **Drag and drop:** Reorder database items, tabs, sidebar pins, and configuration lists more consistently. Pin content by dragging titles, tabs, or nested page icons to the sidebar.
- **Sidebar menus:** Right-click a pinned item to rename it, inspect it, or unpin it, including when the sidebar is collapsed. Inspecting an item no longer requires opening it.
- **All items:** Standalone links, images, PDFs, audio, video, and text appear alongside pages and databases. Separate Flow and Text filters make content easier to find; folders stay in navigation.
- Improved image, PDF, video, and audio viewing, plus clearer document thumbnails aligned to the top of cards.
- Generated thumbnails follow light and dark mode, with improved cache invalidation when content or appearance changes.
- Improved block selection, drag-handle menus, folder navigation, and document editing.
- More consistent menus, dropdowns, form controls, notifications, and keyboard navigation across light and dark mode.

## [0.1.2] - 2026-08-26

### Added

- Added shared sidebar pins for pages and databases, including drag-and-drop reordering.
- Added fullscreen-aware title alignment for macOS windows.

### Changed

- Upgraded the backend to SeaORM 2.0.
- Improved vault card sizing on wide screens.
- Simplified sub-page block presentation and allowed the canvas frame to extend to the bottom edge.

### Fixed

- Preserved in-progress trailing spaces while editing page titles.

## [0.1.1] - 2026-08-19

### Added

- Added Terms of Service.

## [0.1.0] - 2026-08-18

### Added

- Initial Aether release documentation and macOS distribution workflow.
