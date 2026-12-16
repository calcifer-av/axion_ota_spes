# AxionOS updates for the Redmi Note 11 (spes/spesn)

Update feed read by the AxionOS Updater app on calcifer-av's unofficial spes builds
(lineage-23.2, Android 16). Build sources: [calcifer-av/axion_manifest_spes](https://github.com/calcifer-av/axion_manifest_spes).

The device tree points the updater at
`https://raw.githubusercontent.com/calcifer-av/axion_ota_spes/main/OTA/{variant}/{device}.json`,
where `{variant}` is `GMS` or `VANILLA` and `{device}` is `spes`. Until `OTA/GMS/spes.json` exists the updater
reports no updates.

## Publishing a release

1. Upload the zip, the boot images and `SHA256SUMS` as a release of this repo, tagged `axion-<version>-<date>`.
   GitHub release assets must be under 2 GiB; the GMS zip is about 1.9 GiB, so check its size every month and
   move to another host, such as SourceForge, before it reaches the limit.
2. Generate the entry on the build machine and commit it here as `OTA/GMS/spes.json`:
   `scripts/make-ota-json.sh <zip> <download-url>` (from axion_manifest_spes).
3. Add the release notes to the top of `changelog.md`, then push.

Only zips signed with the same release key as the installed build will install; the updater and recovery
reject anything else.

## Entry format

```json
{
    "response": [
        {
            "datetime": 1797320000,
            "filename": "axion-2.9-NOESIS-20261215-UNOFFICIAL-GMS-spes.zip",
            "id": "<sha256 of the zip>",
            "romtype": "UNOFFICIAL",
            "size": 3000000000,
            "url": "<direct download URL>",
            "version": "2.9"
        }
    ]
}
```

`datetime` is the build's `post-timestamp` from `META-INF/com/android/metadata`; the updater only offers
builds newer than the installed one.
