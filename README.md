# Drupal HTML Normalizer

A simple web-based tool to normalize HTML for pasting into Drupal CKEditor Full HTML fields.

## The Problem

When pasting HTML into Drupal's CKEditor (Full HTML mode), Drupal's security filters and CKEditor's sanitization can:

- Strip inline styles
- Remove or modify certain tags
- Break table structures
- Remove script and style blocks
- Strip event handler attributes
- Convert or remove deprecated HTML elements

This often results in broken layouts and lost styling.

## The Solution

This tool pre-processes your HTML before pasting it into Drupal, converting it to a format that Drupal's CKEditor will accept while preserving your styling.

## Features

- **Convert style blocks to inline styles** - Extracts CSS from `<style>` tags and applies them as inline styles to matching elements
- **Remove script tags** - Strips JavaScript that Drupal would remove anyway
- **Remove HTML comments** - Cleans up comments that can cause issues
- **Fix table structure** - Ensures tables have proper `<tbody>` and converts deprecated table attributes to CSS
- **Convert deprecated tags** - Converts `<font>`, `<center>`, `<b>`, `<i>`, etc. to modern equivalents with CSS
- **Clean problematic attributes** - Removes event handlers and editor-specific attributes
- **Fix links** - Adds security attributes, fixes protocol-relative URLs
- **Normalize whitespace** - Optional cleanup of whitespace and formatting

## Usage

1. Open `index.html` in a web browser
2. Paste your HTML into the "Input HTML" textarea
3. Select the conversion options you want
4. Click "Convert HTML"
5. Copy the output and paste into Drupal's CKEditor

## Options

| Option | Description |
|--------|-------------|
| Convert style blocks to inline styles | Extracts CSS rules and applies them directly to elements |
| Remove script tags | Removes all `<script>` elements |
| Remove HTML comments | Removes `<!-- comments -->` |
| Fix table structure | Adds `<tbody>`, converts deprecated table attributes |
| Convert deprecated tags | Converts old HTML tags to modern CSS equivalents |
| Clean problematic attributes | Removes event handlers and editor metadata |
| Fix link targets and protocols | Adds `rel="noopener"`, fixes `//` URLs |
| Normalize whitespace | Collapses whitespace and reformats HTML |

## Installation

No installation required. Simply:

1. Download or clone this repository
2. Open `index.html` in any modern web browser

The tool runs entirely in the browser with no server requirements.

## Browser Compatibility

Works in all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## License

MIT License - feel free to use and modify as needed.
