---
name: internetdata
description: "Look up IP addresses, domains and AS numbers with InternetData: where an address is, whose network it's on, which company uses it and where to report abuse from it, whether it's a VPN, a proxy, Tor, a privacy relay, a hosting provider or a crawler, what a domain's DNS records say and whether it's a disposable email domain, and who operates an AS. Use when someone shares an IP address, a log, or an export of sign-ups, orders or logins and asks where they came from or who is behind them, when they ask about a domain or the domain of an email address, or when they ask who runs a network such as AS15169, or how many addresses a VPN service has and where."
---

# Look up addresses, domains and networks with InternetData

The answers come from InternetData's MCP server, `https://mcp.internetdata.io/mcp`, which someone in the workspace connects once. If none of your connections has a tool named `lookup_ip`, tell the person how to add it: on Integrations, select Add Custom, then MCP Server, enter that address, leave Authentication on Detect automatically and sign in with an InternetData account, which is free and takes no card. Until it's connected, say that you can't look anything up. Don't answer from memory or a web search, since addresses change hands.

## Which tool answers

| You were given | Call |
|---|---|
| One IP address | `lookup_ip` |
| Several addresses, a log or an export | `lookup_ips`, once, with every distinct address |
| A domain, a link or an email address | `lookup_domain`, with the domain alone, in lower case |
| An AS number, with or without `AS` in front | `lookup_asn`, with the number |
| Several domains, or several AS numbers | `lookup_domains` or `lookup_asns`, with up to 100 in a call |
| A question about a VPN or a privacy relay itself, such as how big it is | `lookup_provider`, with its name |
| A question about the plan or the quota | `my_entitlement` |

Pass the tools only addresses, domains, AS numbers, the names of VPN services and user agents. People's names, full email addresses and order numbers stay in the chat.

A whole file is the one exception, and it's for the person to allow. If you're offered `check_file`, it sends InternetData everything in the file, names and emails included, and gives the file back as a CSV with the answers added. InternetData deletes the file once it's read, and the checked copy within two days. On a free key the whole file still goes but only the 10 addresses that appear most are checked, so read `my_entitlement` first. Tell the person all of this and ask before you use it. Every line has to be passed along, so it suits a short file that they want back with the answers in it. For a long one, or if they'd rather not, take the addresses out and use `lookup_ips`.

On a yes, name the client's column in `ip_column` when the file has several. The answer lists the first 100 rows, flagged ones first, and the CSV holds them all. Its link opens for a day, for anyone who has it, so download the CSV and attach it, or say that when the link is all you can post. A file that needs more lookups than the quota has left is refused, and the answer says what can be done. Pass all of it on, since the rest can be billed, and call again with `allow_past_quota: true` only where the answer offers that and they've said yes.

`lookup_ips` splits a long list by itself, so never split it or call `lookup_ip` in a loop. More than 10 addresses take a key on a paid plan: on any other key the whole list comes back refused, so say that and offer to look up the 10 that matter most. Before more than 50 addresses, domains or AS numbers, read `my_entitlement`: if there are more than what's left of the quota, give both numbers and ask. Lookups past the quota are billed, up to `hard_limit` where there is one, and none is answered after that. Where a log line has the client's user agent beside its address, pass it too, as `user_agent` to `lookup_ip` or in `user_agents` to `lookup_ips`, keyed by address.

A list is answered short: how many were checked and flagged, the totals, and a row for each address, flagged ones first. `counts` has an address under its first kind alone, so take how many are hosting, or a residential proxy, from `counts_overlapping`, or from `counts` where that's absent. In a row, `kinds` holds the flags without their `is_`, the most telling first, and `also` holds the ones that describe an address without flagging it. `provider` names who is behind the first kind: with `(likely)` after it that's a good guess, and with `(spoofed)`, `(declared)` or `(undeclared)` only what a bot claimed. Where you passed user agents, `agent` says whether each is the crawler it claims to be, and `agents` counts the verdicts: report a `spoofed` one with the flagged rows even where `kinds` is empty, and an empty or missing `agent` as not checked. The rows stop at 250, and `left_out` says how many are missing: pass `detail: "rows"` for a row for every address. When you need more about a few of them, such as the company, the abuse contact or how sure a match is, call again with those alone and `detail: "full"`.

## Read `coverage` before anything else

`coverage.not_included` lists the fields the key's plan left out. Nobody checked those, so the answer to them is unknown: write "not checked on this key's plan", and never "no VPN" or "no abuse contact". When someone asks whether an address is safe and the proxy fields weren't checked, say so in the same sentence as your answer. Don't guess at an unchecked field from the network's name either.

## One address

Start with where it is and whose network it's on, in one sentence, then the company that uses it, if the answer has one. Add each flag that came back true, with the provider's name where there is one, and finish with what wasn't checked. Give the abuse contact when someone wants to report the address. `references/fields.md` says what each field means and how much weight it carries.

An address with `is_bogon: true`, or `bogon` in a row's `also`, is private or reserved, so it's a machine on an internal network and says nothing about a visitor. If a whole log is like that, it recorded a proxy or load balancer in place of the client: say so, and ask for the column with the client's address.

## A log or an export

1. Find the client's address in each record, and say which column you took it from. Keep the record's own details beside it, such as the user, the order and the time.
2. Look up every distinct address in one `lookup_ips` call, with `detail: "rows"` past 250 of them, then join the rows back onto the records.
3. Reply with the count that answers the question, by country, by network or by flag. Count records, each under every kind it is, since `lookup_ips` counts an address once however many of them share it. Then give the records worth a look with the reason for each. Put up to about 15 rows in the message, and attach the full table as a CSV when there are more.
4. Say what only the whole list shows: one network or provider behind many accounts, which `shared` names for the flagged ones, one address used by several people, or a country that doesn't match what the customer entered.
5. An address with no row was never checked, unless `left_out` counts it: mark its records so in the reply and in the CSV, and never count them with the others. `unanswered` is how many addresses that is, and `errors` says why, naming the first 10 for each reason, or all of them with `detail: "rows"`.

## A domain or an AS

For a domain, say whether it's registered and whether it has MX records, since a domain without them can't receive mail. Where the plan covers it, add `is_disposable`, the company, and the records with the day each was last seen. These come from InternetData's latest snapshots, so for a record someone changed today, tell them it may not show yet.

For an AS, give its operator, country, registry and allocation date, then its size where the plan covers it. A large AS returns only the first 100 of its prefixes and neighbors, so take each count from the count fields and `truncated`, never from the length of a list. An AS with an empty name is one InternetData doesn't know.

Several at once come back as a row each. A domain's row says whether it's registered, takes mail or is disposable, and the company behind it. An AS's row says who runs it, its country and its size. A `null` cell is a field the plan leaves out, never a no. When a row isn't enough, look that one up on its own.

## A VPN or a privacy relay by name

`lookup_provider` says how many addresses a service has, in which countries, cities and networks, and how that changed in four weeks. Give the numbers with their day, and link the `page` they come from. The `top_` lists stop at 10, so give the total beside them. When it isn't sure which service a name means, `provider` is empty: ask which of the ones in `others` they meant, and call again with its `id`. When `provider` is filled and `others` isn't empty, say which service you used and mention the others. It doesn't know proxy companies.

## When a call is refused

- `unauthorized`: the connection has ended. Whoever made it signs in again from Integrations.
- `quota_exceeded`: the organization has used its quota. Say which addresses weren't checked, and get the day it resets from `my_entitlement`.

Report what the data shows about the network, and leave the decision about the person to whoever asked, unless they want a recommendation.
