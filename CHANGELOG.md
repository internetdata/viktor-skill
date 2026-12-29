# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.1.3 - 2026-12-29

### Fixes

- Count an address under every kind it is, not its first alone ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))
- Say how many of a hosting or proxy count are privacy relays ([`8f7f6f9`](https://github.com/internetdata/viktor-skill/commit/8f7f6f9561d375308b325ecc822edaba95887813))
- Say which addresses were never checked, in the CSV too ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))
- Say before a whole file goes that a free key has only 10 of its addresses checked, and attach the checked copy rather than its link ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))
- Report a client that forges a crawler's user agent, and say when an ISP proxy's operator is only likely ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))
- Ask which VPN service was meant when two share a name, and give the total beside a top 10 ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))
- Read an empty cell for a domain or an AS as not checked, never as a no ([`13ae15e`](https://github.com/internetdata/viktor-skill/commit/13ae15e255e1d35e8531f970c017d0c67649006f))

## 1.1.2 - 2026-12-29

### Fixes

- Ask before more than 50 lookups go past the quota, domains and ASNs too, and tell a bot that only claims its name ([`9019f9a`](https://github.com/internetdata/viktor-skill/commit/9019f9aed27c28242472d65c1cee363c8050a262))

## 1.1.1 - 2026-12-29

### Fixes

- Ask before a long list goes past the quota, since that can be billed ([`ed80977`](https://github.com/internetdata/viktor-skill/commit/ed809778a217ebd001c67c9b37bab45b056b5f2d))

## 1.1.0 - 2026-12-29

### Features

- Look up several domains or AS numbers at once, and size up a VPN service by its name ([`908a5fe`](https://github.com/internetdata/viktor-skill/commit/908a5fe06ca92a350d96368270c24560812bb327))
- Read a list answered short, and ask before a whole file goes to InternetData ([`908a5fe`](https://github.com/internetdata/viktor-skill/commit/908a5fe06ca92a350d96368270c24560812bb327))

## 1.0.1 - 2026-12-29

### Fixes

- Say what an ISP proxy's confidence is, with no advice on who to refuse ([`8a22570`](https://github.com/internetdata/viktor-skill/commit/8a2257089b7ee5892cfa42482fed98f9f4ef972d))

## 1.0.0 - 2026-12-25

### Features

- Look up addresses, domains and networks with InternetData in Viktor ([`4b28376`](https://github.com/internetdata/viktor-skill/commit/4b28376e0620ea261c6e6bbbf1400d4fe7e01a3b))
