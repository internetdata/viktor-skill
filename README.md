# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill) InternetData Skill for Viktor

[![license](https://img.shields.io/github/license/internetdata/viktor-skill)](LICENSE)

The official [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill) skill for [Viktor](https://viktor.com), the AI employee in Slack, Microsoft Teams and email.

Ask about an IP address, a domain or an AS number in a chat, or paste a whole export of sign-ups. Viktor says where an address is, whose network it's on and who uses it, what a domain's DNS records say, and who runs an AS. It also says whether an address is a VPN, a proxy, Tor or a server, and which of these your key's plan didn't check.

## Getting Started

First connect the InternetData MCP server. In Viktor, open Integrations, select Add Custom, choose MCP Server and enter:

```
https://mcp.internetdata.io/mcp
```

Leave Authentication on Detect automatically and select Connect. Sign in with your InternetData account and pick the API key Viktor should use. It needs the `ip.lookup` scope, shown as Lookups in the console. Viktor never sees the key.

Then add the skill. Download this repo from Code > Download ZIP and unzip it. In Viktor, open Skills, select Upload skill, drop in the `skill` folder and enter `internetdata` as its Folder name.

A free key, with no card, answers the basics: an address's country, network and reverse DNS name, and whether it's Tor, a privacy relay or anycast. A [paid plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill), at the volume you need, answers more, and looks up more than 10 addresses at a time.

## Try it

- "Where is 45.83.91.1, and whose network is it on?"
- "Here are today's sign-ups. Which ones came through a VPN or a proxy?"
- "Can mailinator.com receive mail, and is it a disposable email domain?"
- "Who runs AS9009?"
- "How many addresses does Mullvad have, and in which countries?"

## What it sends

Viktor sends the addresses, domains, AS numbers and user agents it looks up, and the names of VPN services, to `https://mcp.internetdata.io/mcp`, which calls the InternetData API with the key you picked. The skill tells Viktor to keep people's names, full email addresses and order numbers in the chat, and to ask you before it sends a whole file. We delete the file once it's read, and the checked copy within two days.

The skill is plain Markdown and runs nothing. Our privacy policy is at [internetdata.io/privacy](https://internetdata.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill), and questions go to support@internetdata.io.

## Other Libraries

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=viktor-skill)

## License

This project is licensed under the [MIT License](LICENSE).
