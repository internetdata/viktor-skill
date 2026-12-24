---
name: internetdata
description: "Look up IP addresses, domains and AS numbers with InternetData: where an address is, whose network it's on, which company uses it and where to report abuse from it, whether it's a VPN, a proxy, Tor, a privacy relay, a hosting provider or a crawler, what a domain's DNS records say and whether it's a disposable email domain, and who operates an AS. Use when someone shares an IP address, a log, or an export of sign-ups, orders or logins and asks where they came from or who is behind them, when they ask about a domain or the domain of an email address, or when they ask who runs a network such as AS15169."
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
| A question about the plan or the quota | `my_entitlement` |

Pass the tools only addresses, domains, AS numbers and user agents. Names, full email addresses and order numbers stay in the chat.

`lookup_ips` splits a long list by itself, so never split it or call `lookup_ip` in a loop. More than 10 addresses take a key on a paid plan: on any other key each of them comes back as a `bad_request` error, so say that and offer to look up the 10 that matter most. Where a log line has the client's user agent beside its address, pass it too, as `user_agent` to `lookup_ip` or in `user_agents` to `lookup_ips`, keyed by address, and the answer says whether a crawler is the one it claims to be.

## Read `coverage` before anything else

`coverage.not_included` lists the fields the key's plan left out. Nobody checked those, so the answer to them is unknown: write "not checked on this key's plan", and never "no VPN" or "no abuse contact". When someone asks whether an address is safe and the proxy fields weren't checked, say so in the same sentence as your answer. Don't guess at an unchecked field from the network's name either.

## One address

Start with where it is and whose network it's on, in one sentence, then the company that uses it, if the answer has one. Add each flag that came back true, with the provider's name where there is one, and finish with what wasn't checked. Give the abuse contact when someone wants to report the address. `references/fields.md` says what each field means and how much weight it carries.

An address with `is_bogon: true` is private or reserved, so it's a machine on an internal network and says nothing about a visitor. If a whole log is like that, it recorded a proxy or load balancer in place of the client: say so, and ask for the column with the client's address.

## A log or an export

1. Find the client's address in each record, and say which column you took it from. Keep the record's own details beside it, such as the user, the order and the time.
2. Look up every distinct address in one `lookup_ips` call, then join the answers back onto the records.
3. Reply with the count that answers the question, by country, by network or by flag, then the records worth a look with the reason for each. Put up to about 15 rows in the message, and attach the full table as a CSV when there are more.
4. Say what only the whole list shows: one company or network behind many accounts, one address used by several people, or a country that doesn't match what the customer entered.
5. List each address whose entry is an error as not checked, and never count it with the others.

## A domain or an AS

For a domain, say whether it's registered and whether it has MX records, since a domain without them can't receive mail. Where the plan covers it, add `is_disposable`, the company, and the records with the day each was last seen. These come from InternetData's latest snapshots, so for a record someone changed today, tell them it may not show yet.

For an AS, give its operator, country, registry and allocation date, then its size where the plan covers it. A large AS returns only the first 100 of its prefixes and neighbors, so take each count from the count fields and `truncated`, never from the length of a list. An AS with an empty name is one InternetData doesn't know.

## When a call is refused

- `unauthorized`: the connection has ended. Whoever made it signs in again from Integrations.
- `quota_exceeded`: the organization has used its quota. Say which addresses weren't checked, and get the day it resets from `my_entitlement`.

Report what the data shows about the network, and leave the decision about the person to whoever asked, unless they want a recommendation.
