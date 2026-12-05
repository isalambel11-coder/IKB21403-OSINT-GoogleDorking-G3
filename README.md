# Google Dorking - uitm.edu.my (Group G3)

**Course:** IKB21403 Chapter 3 - Reconnaissance & Footprinting
**Role:** Google Dorking (passive OSINT)
**Target:** uitm.edu.my
**Captured:** 11 Nov 2026, 4:26 PM MYT (current index)

## Query
`site:uitm.edu.my filetype:pdf`

- `site:` limits results to the domain and its subdomains
- `filetype:pdf` finds indexed PDF documents

## Method
Google's existing index only. No scans, no requests sent to UiTM systems.

## Observation
Google showed about 330 PDF results. Page 1 had 10 PDFs from the Korporat, Institutional Repository and main UiTM subdomains (research papers, course outlines, regulations).

## Interpretation
- **Establishes:** the PDFs are publicly indexed
- **Suggests:** UiTM publishes documents openly
- **Does not prove:** a leak or weakness. Result count is not a security score.

## Verification
Opened the SPEKTRUM page on the official UiTM site at 4:31 PM MYT:  https://spektrum.uitm.edu.my. Opening the page was normal browsing, which contacts the web server. The Google search itself did not.

## Confidence and limitation
- **Confidence:** Confirmed
- **Limitation:** Google's index may be outdated and result counts are estimates.

## Evidence
See the `evidence` folder (redacted screenshot).
