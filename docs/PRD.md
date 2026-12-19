# Wortguss PRD

Voice- or prompt-driven 3D model generation for a Bambu Lab A1 with 4-colour AMS.

## Goal

Describe a part by voice or text and get a printable, Bambu-compatible model, without opening CAD. V1 focuses on creating new parts; remixing MakerWorld downloads is secondary.

## Target parts

- Brackets and enclosures
- Gridfinity bins and accessories
- Lego-compatible pieces
- Modular parts, tool holders and organization

## Inputs

- Spoken or typed descriptions
- Caliper measurements for critical fits
- iPhone LiDAR scans for rough overall shape only (accuracy of a few mm)
- Saved tool library: measurements of the user's tools for reuse in holders

## Outputs

- 3MF (multi-part, per-part colour tags for the AMS)
- Editable parametric source kept alongside for later tweaks
- Slicing is done by the user in Bambu Studio, or by MakerWorld cloud slicing

## Shared model spec

One spec format used by both paths, so a part started on the phone can be rebuilt in full CAD on desktop. Specs and files live in a new GitHub repo named Wortguss.

## Path 1: Phone (Claude app)

- Dictate or type the request in the Claude app
- Claude generates an HTML artifact: three.js preview, JS geometry (Manifold or JSCAD), 3MF download
- Iterate by voice or prompt (e.g. make the wall 2 mm thicker)
- Note: artifacts are created in text chats, not voice mode
- Print: upload to MakerWorld with a print profile, then print from Bambu Handy (publishing is acceptable)

## Path 2: Desktop

- Claude Code on a home machine runs Python build123d for full CAD (fillets, STEP export)
- Option: voice requests filed as GitHub issues via the existing issue pipeline; Claude Code builds; portal previews
- Web portal over Tailscale: speak requests, live 3D preview, iterate by voice
- Open the same artifact on desktop, download, print through Bambu Studio
- Extra: one-click open-in-Bambu-Studio link, with the file hosted on the Tailscale portal

## Fit and materials

- Automatic clearance tolerances on mating parts (default about 0.2 mm, tunable)
- PLA defaults; per-material profiles so PETG can be added later
- Printability checks (supports, mesh repair) left to Bambu Studio

## Standard presets

- Gridfinity: 42 mm grid, standard height units
- Lego: 8 mm stud pitch
- Calibration test print to tune Lego stud clutch on the A1

## Colour

- Assign colours per part by voice (e.g. lid in red), mapped to the 4 AMS slots in the 3MF

## Additional features

- Version history per part; revert by voice (e.g. go back to version two)
- Print-time and filament estimates before committing to a print
- STEP export so parts work in other CAD tools (desktop path only)
- Auto-orientation: place parts flat side down to minimise supports
- Auto-split oversized parts with alignment pegs to fit the A1's 256 mm bed
- Parts library of proven designs to reuse and combine
- Embossed or debossed text labels (e.g. Gridfinity bin labels)
- Hardware presets: M3 heat-set inserts, nut traps, magnet pockets
- Print-in-place hinges and snap-fit lids for enclosures
- Photo-to-model: draft a part from a photo taken next to the caliper
- Wall-mount presets for IKEA SKADIS pegboard (hooks, holders, mounts)

## Security

- Generated Python runs on the desktop path: execute CAD code in a sandbox (VM), no network or secrets access
- Prompt injection: treat GitHub issues, downloaded models and scans as untrusted input to Claude Code
- Secrets: scope and store portal, GitHub and Bambu cloud tokens carefully; never in the repo
- Portal reachable only over Tailscale, with authentication
- MakerWorld uploads are public: never upload proprietary or sensitive designs

## Open questions

- Speech-to-text for the portal: browser, local Whisper, or cloud API
- MakerWorld upload friction and review delay
- Spec format details (JSON schema vs code)
- Remixing STL meshes (trimesh) as a later phase
