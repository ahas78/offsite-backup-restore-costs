# Offsite Backup VPS: What a Restore Really Costs, How Long You Need to Keep Copies, and Why 10 Days Is Often Not Enough (With a Pre-Purchase Checklist)

Pulling 2 TB back out of AWS S3 costs roughly $185 in egress fees before you pay for a minute of compute. Pulling the same 2 TB back from a flat-rate VPS with transfer included costs nothing extra. Those two numbers settle most of the offsite backup VPS question; what's left is how far back you can restore to, and whether you can pull out one file instead of the whole machine.

This guide works through all three, plus the sizing math and the restore drill that tells you whether any of it actually works.

> **Short answer for most readers:** a self-managed Linux VPS you reach over SSH, with disk for 2–3× your protected data and outbound traffic that covers at least one full restore. Managed backup add-ons handle last-week rollbacks well and fall apart past their retention window.
>
> 👉 [Check BuyVM's current VPS plans and prices](https://my.frantech.ca/aff.php?aff=7343) — confirm disk size and outbound traffic before you order.

## Three ways to hold an offsite copy

An offsite backup VPS is a plain Linux box with root access and a filesystem your backup tool can write to over SSH. It is not a managed backup service: nothing schedules your jobs, nothing prunes old snapshots, and nothing warns you that last night's run failed. You get a target, and the intelligence lives in rsync, restic or Borg on your production machine.

The three options below are not interchangeable on cost or on what you can recover.

| Option | What you actually get | How you're billed | Restore granularity |
| --- | --- | --- | --- |
| Managed backup add-on (e.g. Contabo Auto Backup on Cloud VPS) | Provider-run daily copies stored off-server | Bundled with the VPS or sold as an add-on | Whole VPS only, 10-day window |
| Self-managed backup VPS | Root SSH, KVM, a filesystem you control | Flat monthly rate, usually with a traffic allowance | Whatever your tool supports |
| Cloud object storage (AWS S3 and similar) | Bucket plus API | Per GB stored, per GB retrieved | File-level, via your tool |

## What the market currently charges, for reference

These are verified reference points, not recommendations. Check any live pricing page yourself before you commit, because promotional terms change.

| Provider / plan | Storage | Outbound traffic | Price | Restore egress |
| --- | --- | --- | --- | --- |
| BulkVM Starter | 2 TB ZFS | 10 TB + unmetered inbound | $5/mo | $0 |
| BulkVM Standard | 5 TB ZFS | 15 TB + unmetered inbound | $10/mo | $0 |
| BulkVM Pro | 15 TB ZFS | 25 TB + unmetered inbound | $30/mo | $0 |
| AlphaVPS Storage VPS | Up to 16 TB (entry tier capacity not stated on the page) | Not billed per GB | From €1.67/mo | €0 |
| Contabo Cloud VPS 4 with Auto Backup | 100 GB SSD | Unlimited | €5.50 list, €4.40/mo for the first 24 months | Included |
| AWS S3 (reference point) | 2 TB stored | Billed per GB | About $47/mo for 2 TB | About $0.09/GB, so roughly $185 per 2 TB |

Contabo's page shows the discounted rate as a first-24-months price and does not publish what the plan costs afterwards, so don't budget past month 24 on that €4.40 figure.

## The restore bill is the number plan pages hide

Storage is the cheap half of this decision. Retrieval is where object storage turns expensive.

A 2 TB dataset parked in S3 costs roughly $47 a month to hold. Restoring all of it costs roughly $185 in egress, which puts the first-month-plus-restore total near $232. A flat-rate backup VPS resets that: a 5 TB plan at $10/mo with 15 TB of transfer included restores 2 TB for $0 in overage.

Three details that catch people out:

- **Verification counts as egress.** Mounting a restic or Borg repository to run `check` reads data back out. On metered object storage, that is billable traffic.
- **A failed restore is billed twice.** Drop a 1.5 TB pull at 80% and retry, and you pay for both attempts. Your traffic allowance needs headroom for a second try, not just a clean first one.
- **Inbound is usually free, outbound is not.** A plan advertising "unmetered" may mean inbound only. Read which direction is metered.

👉 [See how BuyVM structures the monthly price and transfer allowance](https://my.frantech.ca/aff.php?aff=7343) before you assume a big dataset is affordable to get back.

## How far back can you restore? 10 days is a real limit

Managed add-on backups are convenient and tightly bounded, and the boundaries live in the documentation rather than the sales page.

Contabo's Auto Backup, as documented for its Cloud VPS line, runs one backup per day with at least 8 hours between runs: an initial full copy, then increments. It keeps up to 10 backups, each for a maximum of 10 days, deleting the oldest first. Restores go back to the original VPS, overwrite the current data, and take the server offline until the process finishes. The documentation states plainly that restores are whole-VPS restores with no individual-file restore, that Contabo does not guarantee recoverability, and that it does not perform recovery on the customer's behalf. The backup location is chosen by the provider and cannot be selected. Storage VPS, VDS, GPU VPS and dedicated servers are excluded from the add-on entirely.

That set of limits is fine for two scenarios: a bad software update you noticed within the week, and ransomware you detected the same day. It does not cover a corrupted invoice from last quarter, a slow-burning data problem discovered in month three, or an auditor asking for twelve months of monthly copies. And when the only restore path is a whole-machine rollback, recovering one deleted folder means putting every other file on that server back to the same older state.

A self-managed VPS removes the calendar limit. Retention becomes a function of your disk and your tool's policy, so a 2 TB target can hold daily snapshots for a month and monthly ones for a year if the data compresses and deduplicates well.

👉 [Compare BuyVM's plan sizes against your retention window](https://my.frantech.ca/aff.php?aff=7343) if 10 days is shorter than your worst-case detection time.

## Sizing the disk and the traffic

Plan storage at 2–3× the data you protect, then let deduplication pull the multiplier down. Borg and restic store unique chunks, so thirty daily snapshots of a mostly static 100 GB server consume far less than 3 TB.

Two worked examples:

- **400 GB of web files and database dumps, daily for 30 days.** Budget 0.8–1.2 TB of disk before dedup, less after. A 2 TB plan leaves room for a second retention tier.
- **1.2 TB of VM images.** Budget 2.4–3.6 TB, and check whether your tool deduplicates block-level changes; uncompressed disk images with a plain rsync copy will blow past any dedup estimate.

Traffic needs its own sum: one full restore of your largest plausible dataset, plus a retry, plus routine `check` reads. If your production data is 800 GB, a plan with 10 TB of outbound transfer is comfortable and a plan with 1 TB is not, no matter how cheap the storage looks.

## Pick the tool before you pick the plan

Restore granularity comes from software, not from the host. Decide what you need to recover, then buy disk.

- **rsync + cron** for plain file mirroring. Incremental over SSH, available everywhere, no versioning unless you build it with dated directories or hardlinks.
- **restic** for encrypted, deduplicated, versioned backups over SFTP, with retention policies handled by `forget`.
- **BorgBackup** for the same job with strong compression, and the option to run append-only repositories when you have root on the target. Append-only stops a compromised production server from deleting or encrypting its own offsite history.
- **rclone** when you need to bridge to object storage or a NAS, or migrate an existing cloud backup set.
- **Duplicati** if the machine being backed up runs Windows or macOS and you want a GUI.
- **Proxmox Backup Server** if you're protecting a Proxmox cluster and want deduplicated VM images rather than file trees.

Any of these work against a standard Linux VPS with SSH and root. That is the whole appeal of the self-managed route: no proprietary API, no per-request billing, and you can change tools without changing providers.

## Geographic separation and the 3-2-1 rule

Backups in the same building as production are not backups. A fire, a power event, a billing dispute or a provider-wide outage takes both copies at once. The 3-2-1 rule exists for that reason: three copies of the data, on two different media types, with one copy offsite.

A workable version for a single-server shop: production NVMe, a local NAS or attached disk for fast restores, and a VPS in a different city or country for the copy that survives the building. If compliance matters, pick the jurisdiction deliberately, since GDPR and audit archives care where the bytes sit.

## Test a restore, or you have no backup

A backup that has never been restored is an assumption. Put a restore check on the calendar, monthly if you can manage it, and exercise the parts that break quietly: file permissions, symbolic links, ownership, database import into a staging instance, and whether the application actually starts afterwards.

Cheap way to run the drill: restore a subset to a throwaway VM, boot the app, log in, click through the paths that matter. Note how long it took, because that number is your real recovery time, not the figure in your disaster plan.

## Which plan to buy

- **Files and small databases only, under 500 GB:** the smallest flat-rate VPS with at least 2 TB of disk and 10 TB of outbound transfer. Anything larger is unused capacity.
- **Whole servers, VM images or multi-hundred-GB databases:** size at 2–3× protected data and confirm the plan's transfer covers a full restore plus a retry.
- **A defined retention obligation (audit, GDPR, contractual):** choose the region first, then the disk, and skip any product whose retention is capped at 10 days.
- **You just want last week back and nothing more:** a managed add-on bundled with your existing VPS is genuinely simpler, as long as you accept whole-machine restores and a 10-day ceiling.

Before you pay, confirm four things on the order page: the outbound traffic allowance, whether egress is billed per GB, the refund or cancellation window, and whether any "backup" feature included with the plan is an off-server copy or merely a snapshot on the same host. A snapshot on the same disk is not an offsite backup, whatever the feature list calls it.

👉 [Start with BuyVM's smallest plan that fits your dataset](https://my.frantech.ca/aff.php?aff=7343), then run one test restore before you trust it with anything.
