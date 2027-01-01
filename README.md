# Framing

A **Framing** module for [Safelight](https://github.com/anthonyreimche/SafeLight): passe-partout, frames, canvas, crop, shadows, textures and EXIF captions. A top-level tab (like [Print](https://github.com/OPGERUIMD97/safelight-print)).

Export and print use the **on-screen** template only while this module is open. Export from Library or Develop leaves photos unchanged.

For a simple border per photo in Develop, use the separate [Border](https://github.com/OPGERUIMD97/safelight-border) extension.

## Install

In Safelight, go to **View ▸ Extensions** and enter:

```
OPGERUIMD97/safelight-mat-frame
```

Requires the module registry (`registerModule`).

## Usage

1. Open **Framing** (tab, Library toolbar button or **Ctrl+Shift+M**).
2. Select one or more photos and pick a template. Page through them with Previous and Next, or Alt+Left and Alt+Right. The arrow keys stay on the filmstrip.
3. Export or print **from this module**. The Export panel shows the active template, e.g. `Framing: Classic Mat`.

Formats: JPEG, PNG, WebP and TIFF. Filmstrip and Export are docked by default.

## Replaces

[Print Mat](https://github.com/OPGERUIMD97/safelight-print-mat) is discontinued. From Safelight 3.2.6, installing Framing turns it off automatically; use **Import Print Mat** to bring your templates over.

## Changelog

### 3.1.1
- The Exposure settings (EXIF) caption renders again in the preview and the export.

### 3.1.0
- The Framing module follows the Safelight language in French and German. English stays the source language, and older Safelight keeps showing English.

### 3.0.5
- Previous and Next in a Framing selection use Alt+Left and Alt+Right. The bare arrow keys stay Previous photo and Next photo, so the shortcut warning goes away. The page buttons are larger and named.

### 3.0.4
- A photo whose original file is missing is skipped. The page says so, instead of "No source pixels".

### 3.0.3
- Number fields keep what you type until Enter or blur, including a minus sign and a comma.

### 3.0.2
- Add `modules` to panel registration for host-side module scoping.
- Prefer `api.navigation` over raw `useUIStore.activeModule` reads where available.
- Colour inputs stay as hex swatches (Framing stores `#rrggbb`).

### 3.0.1
- Release zip is now built automatically, so Safelight can install the release directly.

### 3.0.0
- Mats and frames only: the Border mode is gone. Borders per photo are the separate [Border](https://github.com/OPGERUIMD97/safelight-border) extension again, with its own templates.
- Renamed to **Framing**.

### 2.2.0
- No longer turns the Border extension off.

### 2.1.1
- Turns off the discontinued Print Mat and Border extensions automatically (`supersedes`, Safelight 3.2.6+).

### 2.1.0
- Framing / Border modes; Import Border.

## License

MIT
