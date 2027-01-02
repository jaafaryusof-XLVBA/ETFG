## What's New in v5.0

### Major Rebrand & UI Redesign
* **Rebranded to GitHub RetroArch Thumbnails Scraper 5.0:** Renamed from *Downloader* (v4.0.6) to *Scraper* to better reflect direct Libretro GitHub repository scraping via SeleniumVBA.
* **Dedicated Artwork Buttons:** Replaced the old `F4` category dropdown with one-click toolbar buttons for **Local**, **Boxarts**, **Logos**, **Snaps**, and **Titles**.

### VBA & Under-the-Hood Improvements
* **Streamlined Artwork Sync (`SyncArtWork`):** Replaced `SyncDataValidation` with `SyncArtWork`, writing extracted category folder names directly to `Named_Art` without Data Validation overhead.
* **Cleaner Macro Execution:** Removed the obsolete `Application.Ready` dropdown guard clause since category selection is now button-driven.
* **Updated Auto-Updater:** Pointed the built-in `CheckForUpdate` routine to the new `RetroArch Thumbnails Scraper` entry and `RetroArch-Thumbnails-Scraper-Updates` repository folder.
