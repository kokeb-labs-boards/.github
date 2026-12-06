<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark-dark.svg">
  <img src="https://raw.githubusercontent.com/kokeb-labs/.github/main/brand/mark/mark.svg" alt="" width="96" height="96">
</picture>

# Kokeb Labs Open Boards

Open development boards built around the [Kokeb Labs drivers](https://github.com/kokeb-labs-drivers): each board is
designed in KiCad, documented from its requirements down to its test results, and shipped with the driver and example
firmware that runs it. Use one as a bench kit, as a reference design, or as the starting point for your own product.

*Kokeb (ኮከብ) means "star" in Amharic.*

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Design tool: KiCad](https://img.shields.io/badge/design-KiCad-informational)
![Status: concept](https://img.shields.io/badge/status-concept-lightgrey)

[**Boards**](#repositories) · [Parts library](https://github.com/kokeb-labs-open-boards/kokeb-libs) ·
[Circuit blocks](https://github.com/kokeb-labs-open-boards/kokeb-blocks) ·
[Start a board](https://github.com/kokeb-labs/board-template) · [Portal](https://kokeb-labs.github.io/)

> **Early days.** The organisation, the template and the first board are being set up. Nothing here has been
> manufactured or verified on hardware yet; each board's `board.yml` says where it stands.

## The Kokeb Labs family

| Organisation | What it holds |
| --- | --- |
| [Kokeb Labs Platform](https://github.com/kokeb-labs) | Handbook, CI, templates (including the board template) and the portal |
| [Kokeb Labs Drivers](https://github.com/kokeb-labs-drivers) | The chip drivers the boards are built around, and the MCU ports |
| **Kokeb Labs Open Boards** | You are here: boards, KiCad libraries and circuit blocks |
| [Kokeb Labs HIL](https://github.com/kokeb-labs-hil) | Hardware-in-the-loop stations for testing firmware on real boards (private) |

Each board is traced from what people need down to the part on the board and its test results, as the
[platform's board trace](https://github.com/kokeb-labs/.github/blob/main/docs/diagrams/board-trace.svg) shows.

## Repositories

| Repository | What it is |
| --- | --- |
| [`board-bmp581-breakout`](https://github.com/kokeb-labs-open-boards/board-bmp581-breakout) | The first board: a breakout for the BMP581 pressure sensor and its driver. Concept stage |
| [`kokeb-libs`](https://github.com/kokeb-labs-open-boards/kokeb-libs) | KiCad symbols, footprints and 3D models, each with a review status and a datasheet reference |
| [`kokeb-blocks`](https://github.com/kokeb-labs-open-boards/kokeb-blocks) | Reusable circuit blocks (power, interfaces, sensor front ends) that boards are assembled from |
| [`board-template`](https://github.com/kokeb-labs/board-template) | Start a new board: record, trace, checks, CI |

## What every board meets

| | |
| --- | --- |
| **Traced** | Needs, requirements, risks and verifications linked by version; the check runs in CI |
| **Built on the drivers** | Pins, supply ranges and reference circuits follow the driver's `hardware.yml` and the datasheet revision it names |
| **Honest about status** | `board.yml` states the status, the revision and the intended use; nothing is called verified without evidence |
| **Reviewed** | A person who did not draw it signs off the schematic and the layout |
| **Open** | Public repositories; software and documentation MIT; the hardware licence is decided before the first release |

These boards are evaluation and development kits for people who build their own products. They are not medical
devices and are not intended for diagnostic, therapeutic or patient-connected use. A release carries an
[evidence pack](https://github.com/kokeb-labs/board-template/blob/main/docs/evidence-pack.md) that an integrator can
use in their own design file; it supports their process and does not replace it.

## Get involved

| You want to | Go to |
| --- | --- |
| Use a board or a part | Clone the repository; each board's `board.yml` states its status and revision |
| Start your own board | [`board-template`](https://github.com/kokeb-labs/board-template) |
| Add a symbol, footprint or circuit block | A pull request to [`kokeb-libs`](https://github.com/kokeb-labs-open-boards/kokeb-libs) or [`kokeb-blocks`](https://github.com/kokeb-labs-open-boards/kokeb-blocks); read [Contributing](https://github.com/kokeb-labs-open-boards/.github/blob/main/CONTRIBUTING.md) first. Every commit is signed off (`git commit -s`) |
| Review a schematic or layout | Say so in a [discussion](https://github.com/orgs/kokeb-labs-open-boards/discussions); a reviewer who did not draw the board is what moves it forward |
| Ask for a chip driver | [Request a driver](https://github.com/kokeb-labs-drivers/driver-requests/issues/new?template=request-driver.yml) |

This organisation holds the boards and the parts they are built from, and nothing else. How needs, requirements,
drivers, boards and releases fit together is described at [Kokeb Labs](https://github.com/kokeb-labs), which also
holds the CI and the [engineering standard](https://kokeb-labs.github.io/handbook/).

## Security

Report a vulnerability privately, as the
[security policy](https://github.com/kokeb-labs-open-boards/.github/blob/main/SECURITY.md) describes, never in a
public issue.
