# LisaWeb
LisaWeb is a lightweight, deployable web application that allows users to import a folder's path metadata and open files directly in their browser.

---

![LisaWeb](https://raw.githubusercontent.com/mdbench/LisaWeb/master/demo.png)

---

## Functionality

* **Mounted Root Handles & IndexedDB Persistence:** Mount local directories via the File System Access API, store root handles, indexed entries, tags, and recent files in IndexedDB, and switch between mounted roots with per-root read-permission status badges.
* **Fluid Total-Lot Progress & Chunked Scanning:** Scans directory trees and persists entries in chunks with a progress bar driven by overall lot progress rather than per-handle or per-cursor-step movement.
* **7-Day Scheduled Rescan:** Tracks the last 7-day full rescan timestamp in `localStorage` (`lisaweb_last_7day_scan_v1`) and automatically rescans authorized mounted roots when 7 days have elapsed on page load.
* **Quick Handle Check on Load:** Runs a lightweight permission and handle check across loaded root handles during startup without walking directory entries on load.
* **Top 5 Recent Files:** Tracks opened, previewed, or downloaded files and displays up to the 5 most recent files in the sidebar for quick reopening.
* **Global Tag Filtering & Custom Tags:** Assign and edit tags on files and folders via right-click context menu or row controls, filter by tag across the entire indexed tree regardless of current folder depth, and combine tag filtering with text search, scope, and type filters.
* **Grid & Details Views, Quick Preview & Viewport-Clamped Workspace:** Switch between grid and details table views with breadcrumb, Back, Up, and Root navigation, preview supported files in a modal or open them in a new tab, and scroll inside a height-clamped explorer card without scrolling the full page.

## Due-Outs
- Add plugins/extensions capability

## Want to contribute?
Send me a pull request.