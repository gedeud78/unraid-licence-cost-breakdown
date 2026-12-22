# Unraid Black Friday Sale: was the discount worth waiting for, which tier do you need, and what does a licence really cost over five years? (full price table + update-fee math)

Unraid's 2026 Cyber Weekend promotion ran from 25 to 30 November and is closed. During it, Starter dropped from $49 to $39.20 and Unleashed from $109 to $81.75, while Lifetime stayed at $249 with no discount attached. List prices are back at **$49 / $109 / $249**, each a one-time perpetual licence.

That leaves drive count as the thing that actually decides your purchase. Starter's ceiling is six attached storage devices in total, and parity counts against it, which is where most first-time buyers get caught.

> **Short answer:** a server that will stay at six devices or fewer should take Starter at $49. If you already know the array will pass six devices, Unleashed at $109 is cheaper now than upgrading later. If you expect to keep paying the $36 yearly update fee, Lifetime at $249 overtakes Unleashed around year four.
> 👉 [See the current Unraid licence prices](https://unraid.net/pricing?via=a68991)

## All three licences, at the price you'd pay today

Every tier ships the same software: parity-protected network storage, Docker containers, virtual machines, the community app catalogue of 10,000+ apps and plugins, VPN and Tailscale remote access. Nothing is held back from the cheap licence. What changes is how many drives you can attach and how long new releases keep arriving.

| Licence | Storage devices | Updates included | Price (one-time) | Buy |
| --- | --- | --- | --- | --- |
| Starter | 6 attached storage devices in total; the array limit of 6 includes parity | 1 year, then optional $36/year | **$49** | [Get Starter](https://unraid.net/pricing?via=a68991) |
| Unleashed | No licence cap on total devices; array up to 30 (28 data + 2 parity) | 1 year, then optional $36/year | **$109** | [Get Unleashed](https://unraid.net/pricing?via=a68991) |
| Lifetime | Same as Unleashed | Life of the product | **$249** | [Get Lifetime](https://unraid.net/pricing?via=a68991) |

Prices are in USD. Unraid states a perpetual licence: if you stop paying for updates, the software keeps running.

## What the Black Friday sale actually discounted

The 2026 sale took 20% off Starter and 25% off Unleashed, and the price changed at checkout without a promo code to hunt down. The headline "up to 30%" came from the upgrade path rather than the new-licence discounts.

The published terms for the 25–30 November window were:

- **Starter $39.20** instead of $49 (20% off)
- **Unleashed $81.75** instead of $109 (25% off)
- **Upgrades to Unleashed 30% off**, with the Starter → Unleashed path listed at $48.30 against a $69 reference price
- **A second licence at 50% off** ($24.50 for Starter, $54.50 for Unleashed) when added to a qualifying new licence, eligible upgrade, or manual update extension
- **Lifetime $249**, unchanged, with no confirmed discount

Worth waiting eleven months for? The saving was $9.80 on Starter and $27.25 on Unleashed. If you were buying inside that six-day window anyway, it was free money. If you are buying now, waiting most of a year to shave $10 off a five-year spend of roughly $193 is a bad trade, and there is no published commitment that the same promotion returns.

One detail that trips people up: the half-price second licence is a separate key for a second machine. It is not a way to push one server past six devices. Unraid's own example of a good second-licence use is an off-site backup at a relative's house or a test box for trying containers before they touch the main array.

## What you actually pay after year one

Starter and Unleashed include one year of updates. After that, staying current costs an optional **$36 per year, per licence**. Skip it and here is what happens, according to Unraid's licensing documentation: your licence stays yours, your installed version keeps running indefinitely, and you still receive patch releases within your current minor version while that minor version is supported.

The part almost nobody mentions before purchase is the support window. Lime Technology supports the two most recent publicly released minor versions at any given time, and a "public" release includes beta and release candidate builds. When a newer minor or major version goes public, the oldest supported minor hits end of life. From that point you can keep running it, but you get no further security patches or bug fixes until you extend the licence and move to a supported version.

Put the numbers side by side, assuming you want current releases every year:

| Licence | Year 1 | Update fees, years 2–5 | Total at year 5 |
| --- | --- | --- | --- |
| Starter | $49 | $36 × 4 = $144 | **$193** |
| Unleashed | $109 | $36 × 4 = $144 | **$253** |
| Lifetime | $249 | $0 | **$249** |

Lifetime and Unleashed-with-updates cross over in the fourth year. Keep a server for six or seven years, which is normal for this kind of hardware, and Lifetime is the cheaper of the two. Starter stays cheapest for about six and a half years.

👉 [See what the Lifetime licence costs today](https://unraid.net/pricing?via=a68991)

## Starter's six-device cap, in real builds

The documented limits are tighter than the marketing shorthand suggests, and they are the single best reason to move up a tier.

| Limit | Starter | Unleashed and Lifetime |
| --- | --- | --- |
| Parity-protected array | Up to 6 devices, including parity | Up to 30 (28 data + 2 parity) |
| Named pools | Up to 6 | Up to 34 |
| Devices per pool | Up to 6 | Up to 200 |
| Total attached storage devices | Up to 6 | No licence-imposed cap |

That last row is the one that matters. Six is a total attached-device figure, not a data-disk figure. A six-bay build with one parity drive stores data on five disks. Add a cache SSD and you are down to four data disks plus parity plus cache. Buy Starter planning a "six-drive NAS" and you will hit the ceiling with an empty bay.

Unleashed's "unlimited" deserves the same care. It lifts the licence cap, not physics: 30 devices in the array, 34 pools, 200 devices per pool are the documented ceilings, and hardware still applies.

## Which tier fits which build

**Take Starter** if the machine is a compact media box, a backup target, or a first homelab that will not keep collecting disks. Six devices is plenty for four data drives, one parity drive and a cache SSD, and the $60 you don't spend on Unleashed buys a hard drive.

**Take Unleashed** the moment you can name the drives you plan to add beyond six. The upgrade path exists, but buying twice costs more than buying once, and the practical freedom of never counting bays is the whole point of the platform.

**Take Lifetime** if you value current releases and intend to keep the server for four years or more. The math above is the entire argument: $249 once versus $109 plus $36 every year after the first.

**Buy a second licence** only when there is a genuinely separate machine. Two servers, two fees, and the update extension applies per licence.

## If you already own a licence, check before you pay to upgrade

Upgrade pricing exists for owners whose current ceiling has become a real bottleneck, and during the 2026 sale eligible Starter, Basic and Plus owners could move to Unleashed at a discount. The rule that keeps you out of trouble: upgrade when the limit is blocking an expansion you actually want, and stay put when it isn't.

Legacy licences need extra care. Basic and Plus are retired lines sold before the March 2024 switch to Starter, Unleashed and Lifetime. Nothing in Unraid's published terms confirms that a legacy lifetime-update entitlement automatically follows you into a new tier, so confirm your own position in the account portal before assuming an upgrade improves your update rights.

👉 [Check your upgrade price in the Unraid account portal](https://account.unraid.net/buy?intent=upgrade&via=a68991)

## Buying after the sale, and the free route in

Unraid offers a 30-day trial with full functionality and no storage-device limit. It can be extended twice by 15 days, for 60 days total, and initial validation needs an internet connection at boot. For anyone unsure between Starter and Unleashed, running the trial with your real drive count settles it faster than any comparison table.

There is no confirmed Lifetime discount to wait for, in this sale or any other. If a promotion does return, the 2026 precedent is that the discount applied automatically at checkout, so there is no code to find and no reason to pay a coupon site.

👉 [Start the 30-day Unraid trial](https://unraid.net/trial?via=a68991)

## Four things to confirm before checkout

**Licence binding and transfers.** The licence attaches to the GUID of your USB boot device. The first transfer to new media can be done at any time; after that the automated system allows one transfer every 12 months. Needing a second transfer sooner means contacting support with the old and new GUIDs. Buy decent USB media, because a drive without a unique GUID will not register at all.

**Currency and fees.** Prices are quoted in USD. Card foreign-exchange fees and local taxes can push the final charge above the figure on the page, which is why non-US buyers regularly report paying more than the sticker.

**The update clock starts at purchase.** A licence bought now has its one year of updates starting now, whether or not the server is built yet.

**No subscription, despite the annual fee.** Unraid has not moved to a mandatory subscription. Starter and Unleashed are perpetual licences with an optional annual update extension, and the server does not stop when a payment lapses. Anyone who tells you otherwise is describing software Unraid doesn't sell.

## Who shouldn't buy Unraid

If your priority is ZFS-first storage with a rigid, symmetrical pool design, TrueNAS SCALE is the natural alternative. If you want vendor hardware with an appliance-style interface and no assembly, Synology fits that job. Unraid's argument is narrower and specific: mixed drive sizes, one disk added at a time, containers and VMs on the same box. If none of that describes your plans, the licence is $49 you don't need to spend.

## Questions buyers actually ask

**Is Unraid a subscription now?** No. Since 27 March 2024 new buyers choose Starter, Unleashed or Lifetime, all perpetual. Starter and Unleashed include one year of updates, then an optional $36 annual extension. Lifetime includes updates for the life of the product.

**Do I need a promo code for the Black Friday price?** No. In 2026 the discount applied automatically at checkout and the price displayed in USD.

**Can a second Starter licence raise one server's six-device limit?** No. It is a separate licence for a separate machine, and the qualifying purchase is what unlocks the half-price rate.

**What happens if I never pay the update fee?** The server keeps running your installed version indefinitely and you keep receiving patch releases for that minor version while it remains supported. Once it reaches end of life you get no security fixes until you extend and update.

**Does Lifetime ever go on sale?** No confirmed discount exists. Treat $249 as the price and buy it on the update math, not on hope.

## The decision rule

Count the drives you will actually attach, including parity and any cache or pool device. Six or fewer, now and later: Starter at $49, and put the difference toward a disk. Seven or more, or any real chance of getting there: Unleashed at $109, bought once instead of upgraded into. Planning to keep current releases for four years or more: Lifetime at $249 beats Unleashed plus fees from year four onward.

Two things to verify on the page before you pay: that the tier's device figure matches your build once parity is counted, and that you are buying the licence outright rather than an update extension you didn't need yet.

👉 [Pick your tier at the current price](https://unraid.net/pricing?via=a68991)
