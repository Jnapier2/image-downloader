# Image Downloader

[![CI](https://github.com/Jnapier2/image-downloader/actions/workflows/ci.yml/badge.svg)](https://github.com/Jnapier2/image-downloader/actions/workflows/ci.yml)

Image Downloader turns permitted collection from public pages or direct image URLs into a controlled, repeatable workflow. It combines bounded discovery, streamed validation, duplicate controls, and recoverable state so users can collect usable media without losing track of what ran or where files were written.

[Download the current Windows package and checksum](https://github.com/Jnapier2/image-downloader/releases/tag/v2026.08.09.1-security.1). The package is the security refresh of application version 2026.08.09.1. The Windows launcher checks the Python environment before processing images, and session files stay in the project folder by default.

## Collection safeguards

- Standard HTTP mode for predictable page and direct-image workflows.
- Optional Playwright mode for trusted, JavaScript-rendered pages only.
- Defensive rejection of executable/archive extensions, dangerous content types, oversized files, corrupt raster payloads, and active SVG content.
- Windows reserved device names are neutralized and Unicode bidirectional controls are removed before output paths are allocated.
- Use trusted, permitted HTTP(S) sources. This release does not provide private-network isolation: URL normalization is not a destination allowlist, and redirects and browser subrequests are not screened against private addresses. Do not use URLs containing credentials or process untrusted links from a sensitive network.
- Persisted URL evidence redacts embedded credentials and common signed-query fields while retaining non-sensitive routing context and an exact-input SHA-256 correlation digest.
- Duplicate controls at URL, SHA-256 content, filename-conflict, and perceptual-fingerprint layers.
- Validator-gated partial resume, atomic finalization, adaptive concurrency, bounded retries, and optional same-computer duplicate protection.
- A project-local queue is saved automatically and can recover unfinished work after an interruption; the queue is bounded at 100 items and active transfers never exceed three.
- Each session produces a readable latest-download list plus a timestamped ledger for follow-up and reconciliation.
- Downloads, logs, state, temporary files, reports, and support exports remain project-local unless an absolute external download folder is explicitly configured and validated.
- A strict five-second per-image network budget covers HEAD preflight, GET attempts, bounded backoff, reconnects, and streamed transfer; page discovery keeps its separate limit.
- Completed media uses the Windows hidden-file attribute by default as a privacy-conscious filing option; the setting can be disabled without changing file contents.

Downloaded bytes remain provisional until output-path, type, size, decode, duplicate, and integrity checks pass. Resume improves continuity, while atomic finalization prevents a partial or suspect transfer from being presented as complete. Content checks do not replace network isolation or malware protection.

This tool does **not** bypass authentication, paywalls, access controls, robots/site policy, or technical restrictions. Confirm that the content owner and the relevant site permit each download.

## Quick start

Requirements: Windows 10/11 and Python 3.11 or newer. Image processing requires Pillow 13. The Windows launcher checks the selected Python environment and installs the supported dependencies from requirements.txt when needed. For an existing manual setup, rerun the installation command below with the same Python interpreter.

For the normal Windows workflow, extract the release to a writable folder and run `GatewayImageDownloader.bat`. Existing shortcuts that use `run_image_downloader.bat` continue to work through a compatibility redirect.

For a manual Python setup:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item image_downloader_config.example.json image_downloader_config.json
python image_downloader.py --standard
```

Paste a permitted page or image URL at the prompt. For a one-shot, non-interactive preview:

```powershell
python image_downloader.py --standard --dry-run --url "https://example.org/gallery"
```

`GatewayImageDownloader_DiagnosticsExport.bat` creates a redacted, offline support bundle without starting a download. `GatewayImageDownloader_SafeBrowser.bat` launches the optional trusted-site browser mode.

## Optional browser mode

Use browser mode only for trusted sites that require client-side rendering:

```powershell
python -m pip install -r requirements-browser.txt
python -m playwright install chromium
python image_downloader.py --browser-mode
```

Browser mode is not a bypass mechanism. It does not automate login or grant permission to retrieve restricted content.

## Configuration

`image_downloader_config.example.json` lists the safety and performance controls. On first run, the application fills omitted values from bounded defaults and writes the resolved settings to the local configuration. Git excludes runtime configuration, downloaded media, indexes, logs, reports, partial transfers, and exports.

The versioned configuration centralizes network timeouts, worker and retry bounds, content limits, duplicate policy, resume policy, browser scope, visibility defaults, and the output destination contract. Relative output paths cannot escape the project root; external destinations require `output_mode` to be set explicitly.

## Verification

```powershell
python image_downloader.py --verify-release
python image_downloader.py --self-test
python -m compileall -q image_downloader.py tests
python -m unittest discover -s tests -v
```

The release gate checks the running version, build identity, canonical launcher, output roots, and SHA-256 of every managed release file before network activity. The built-in self-test exercises a temporary local server. The repository suite checks release identity, bounded defaults, project-local output, URL scheme handling, dangerous-content classification, SVG active-content detection, safe filenames, resume parsing, URL-evidence redaction, and launcher ordering. Browser dependency checks confirm import compatibility; they do not establish browser isolation or end-to-end site compatibility.

## Boundaries

- Arbitrary sites can change markup or policy without notice.
- Discovery is intentionally bounded; this is not a crawler or archival guarantee.
- The user is responsible for copyright, license, privacy, rate-limit, and site-policy compliance.
- No downloaded media, credentials, browser profile, runtime diagnostics, executable, or generated package index is included.
- Source and documentation terms are defined in [LICENSE.md](LICENSE.md).

## Portfolio and rights

[Portfolio](https://jerry-napier-portfolio.netlify.app/) · [GitHub profile](https://github.com/Jnapier2)

Copyright © 2026 Gateway Information Group LLC. All rights reserved. Third-party components and services retain their own rights and terms.
