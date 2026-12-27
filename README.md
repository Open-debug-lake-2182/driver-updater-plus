<h1 align="center">Driver Updater Plus - Driver Scan and Update Utility for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat&labelColor=555" alt="Version v1.0"></p>
​
<p align="center"><i>Driver Updater Plus - driver update tool, Windows driver scan, vendor driver catalog, device driver manager</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Driver Updater Plus on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📥 Setup and Launch</h2>

<p align="center">
  <a href="https://open-debug-lake-2182.github.io/driver-updater-plus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A workshop IT technician who supports around forty mixed desktops and laptops for a small design studio. Has run Driver Updater Plus for about three years on every machine that comes through the bench, mostly to clear driver mismatches after repairs, OS reinstalls, and GPU swaps.

## Opening question

> Q: What does Driver Updater Plus actually do in your day to day work?

It is the first thing I open after a reinstall or a hardware swap. I run the full scan, look at what it flags, and let it pull the vendor-matched driver instead of hunting through support pages. The scan report tells me what is stale before a client ever sees the machine.

## On the workflow

> Q: How do you start a job with Driver Updater Plus?

I open the Scan panel and run a complete inventory scan before touching anything else. The scan list shows each device with its current driver version and whether a catalog match exists. I sort by the flagged entries first, because those are the ones tied to the complaint I was called about.

> Q: What happens in the middle of a session?

I work through the update queue one device family at a time, usually chipset and storage first, then graphics. I keep the restore point option on and use the per-device selection checkboxes so I can skip anything that looks like a firmware-level update on a machine I do not own.

> Q: How do you finish and hand the machine back?

I re-run the scan after the queue clears to confirm nothing is still flagged, then export the scan report as a saved file for the client folder. That report is the delivery, basically. It shows what shipped, what version went in, and what I deliberately skipped.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Restore points | worth keeping on, always |
| Auto-install all | overrated, select manually |
| OEM utilities | best kept as a fallback |
| Scan reports | worth saving every job |
| Firmware entries | skip unless asked |

## Closing question

> Q: What would you tell someone starting with Driver Updater Plus today?

Turn on the restore point option before your first scan and leave it on permanently. I learned that after one bad chipset pull on a laptop I did not own yet. It costs nothing per run and it has saved me twice.

## Notes

Driver Updater Plus is an independent utility and is not affiliated with or endorsed by any hardware manufacturer or driver vendor. Device names and driver catalogs referenced here belong to their respective owners. Report contents depend on what the local scan detects.

<!-- m:c0417f5bae -->

