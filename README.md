# OneOfficeAutomation Customer Build

What end customers get: releases of ONEOFFICEAUTOMATION. Emptied on 2026-10-30; earlier files are in the history, and releases v0.1.0 and v0.1.1 stay under Releases.

## Where the installation files are

From the next release on, the installation files (`ooa-setup-<version>.zip`, `ooa-customer-<version>.zip`) are on
**https://downloads.oneofficeautomation.com**. Sign in with your oneofficeautomation.com account; your licence decides
which files you can download. Scripts use a download key made on your customer page in the Licenses portal.

Each release here keeps its signed manifest (`ooa-<version>.manifest.json`) and its software bill of materials, so you
can check a download: `ooa release verify ooa-<version>.manifest.json`, or compare the SHA-256 values in it.
