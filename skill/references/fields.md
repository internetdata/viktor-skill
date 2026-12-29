# What each field means

A field missing from an answer and named in `coverage.not_included` wasn't checked, and neither was a `null` in a domain's or an AS's row. A field that is there and `false` was.

In a list's rows the flags lose their `is_`: `vpn` there is `is_vpn` here. An empty `kinds` means that nothing was found among what was checked.

## Where and whose

- `location`: the country and timezone, and on a paid plan the region, city and coordinates. For a VPN or a proxy it's where the server or the exit stands, so the person can be somewhere else.
- `asn`: the network that announces the address, with its number and name. On a paid plan `asn.type` says what kind of network it is, such as an ISP, a hosting company or a business.
- `company`: who uses the address, which is often a customer of the network. An office shows its own company here while `asn` shows its internet provider.
- `abuse`: who takes abuse reports for the address, with an email address where one is published.
- `hostname`: the reverse DNS name. Whoever runs the address sets it, so it's only a hint.
- `reverse_ip`: how many domains point to the address, with the most popular ones.

## People hiding where they are

- `is_relay`: a privacy relay such as iCloud Private Relay, which many iPhone users have on. Read this one first: a relay runs on hosting networks, so its address is often `is_hosting` as well and sometimes a proxy too. Report it as a relay, and where a count of hosting or proxies has relays in it, say how many.
- `is_vpn`: a VPN, with its provider in `vpn.provider_name` where it's known. Many people use one for work or for privacy.
- `is_tor`: a Tor node. The field doesn't say which kind, so write "Tor node" and not "Tor exit".
- `is_resproxy` and `is_mobproxy`: a residential or mobile proxy. The address belongs to a home or a phone, and someone else's traffic goes out through it. On a sign-up or an order this is the one to look at first.
- `is_dcproxy` and `is_pubproxy`: a proxy in a data center, or one that anyone can use for free.
- `is_ispproxy`: a proxy server on address space that an internet provider registers or announces. `ispproxy.confidence` says how sure we are: `high`, `medium` or `low`. Below `high`, the provider it names is only the likely one.

## Machines

- `is_hosting`: a hosting or cloud network, so most likely a server or a script.
- `is_cdn`: a CDN's address, which usually fetches a page for someone else.
- `is_bot`: a crawler, a monitor or another automated client uses the address. `bot.identity` is `verified` when the operator vouches for the address, `declared` when the client only names itself, `spoofed` when it claims a bot whose operator uses other addresses, and `undeclared` when it poses as a browser. `spoofed` and `undeclared` are the ones to point out.
- `user_agent`, only when you passed one: `verdict` is `verified` for the real crawler, `spoofed` for a client forging its agent, `unverifiable` where no published list can confirm it, and `not_bot` for a browser, an app or a script.
- `is_ssh`, `is_smtp`, `is_web`, `is_dns_resolver`: a server of that kind answered on the address, which a home connection rarely has.
- `is_anycast`: the address is announced from many places at once, as `8.8.8.8` is, so its country says little.

## Crowds behind one address

Several accounts on one of these are expected, so don't report them as a pattern.

- `is_carrier`: a mobile carrier's address, with its name in `carrier.name`.
- `is_satellite`: a satellite operator's, with its name in `satellite.provider_name`.
- `is_place`: the network of an airport, a hotel, a campus or another place, which `place` names where the plan covers it.

`is_bittorrent` means a BitTorrent client was seen on the address in the last 90 days, which is common at home and says nothing about fraud.
