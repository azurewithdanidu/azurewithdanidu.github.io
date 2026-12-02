---
title: "Azure Weekly Updates - Week of November 30, 2026"
date: 2026-11-30
categories:
  - "azure"
  - "weekly-updates"
  - "cloud"
tags:
  - "azure-updates"
  - "bicep"
  - "cloud-news"
  - "networking"
  - "storage"
  - "foundry"
  - "postgresql"
  - "sql"
---

Howdy Folks,

It has been a little while since the last weekly roundup, and Azure clearly did not wait around for me. The past seven days were quieter on the headline front than some weeks, but if you work in networking, storage, or databases, there is a surprising amount here that changes how you design things. And if you are building AI agents on Foundry, the platform team just handed you a whole stack of governance knobs you did not have last month.

The theme I kept coming back to this week was *guardrails you can actually use*. Routing that scales without a tangle of UDRs, backups that nobody can quietly delete, budgets that stop an agent before the bill arrives. Let's get into it.

## Highlight of the Week: ECMP Routing Comes to User-Defined Routes

Let me tell you about a conversation I have had more times than I can count. A customer has a pair (or a cluster) of network virtual appliances in the hub, and they want traffic from the spokes spread across all of them. The options have always been a bit awkward: put an internal load balancer in front of the appliances and point your UDR at the load balancer's frontend IP, or carve your address space up and point different routes at different appliances. Both work. Neither is elegant, and the load balancer path adds another component to size, monitor, and explain in the design review.

**[Equal-Cost Multi-Path (ECMP) routing for Azure Virtual Network is now in public preview](https://azure.microsoft.com/updates?id=582326)**. In plain terms, a single user-defined route can now carry **2 to 16 next-hop IP addresses**, and Azure distributes the traffic across them.

Here is why this matters. Your aggregate throughput is no longer capped by what one appliance can push. If one firewall VM tops out at a certain bandwidth, you add more next hops to the same route and scale horizontally without inventing new subnets or new route tables. Microsoft is pitching this at bandwidth-hungry AI workloads and large data platforms, and that is fair, but I think the bigger win is for every hub-and-spoke environment that has been quietly running a load balancer sandwich just to get traffic spread across two appliances.

A few things I would check before you rush in. Confirm how the preview handles flow symmetry with your appliance vendor (stateful firewalls care deeply about return traffic landing on the same box), confirm what happens to a next hop that goes unhealthy, and read the [ECMP section of the UDR documentation](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#equal-cost-multipath-routing-for-user-defined-routes-public-preview) before you touch production. It is preview, so treat it like one. But this is a feature I have wanted for years, and I am genuinely pleased to see it.

## Azure Storage Finally Speaks IPv6

This one is overdue, and I am glad it landed. **[IPv6 support for Azure Storage is now in public preview in all public regions](https://azure.microsoft.com/updates?id=582247)**. You can publish dedicated IPv6 endpoints for a storage account, and IPv6-capable clients connect natively with no translation gateway or proxy in the middle. Your existing IPv4 endpoints do not change, so nothing breaks by turning it on.

The preview covers Blob, Files, Table, and Queue when you are using the REST APIs or the Storage SDKs, and there is no extra charge to enable it beyond your normal transaction costs.

If you have been building dual-stack networks and hitting the "well, storage is still v4 only" wall, that excuse just went away. Between this and the IPv6 WAF support from a few weeks back, the IPv6 story on Azure is filling in the gaps quickly. The [storage IP documentation](https://aka.ms/storage/ip) has the details on enabling it.

Also on the storage front, **[Azure File Sync is now available in Australia Central, Australia Central 2, Austria East, Chile Central, Denmark East, and Mexico Central](https://azure.microsoft.com/updates?id=582307)**. For my fellow Australians working with government or regulated customers that need to stay in the Canberra regions, that one is worth noting.

## Databases Get Safer Backups and Smarter Upgrades

Three solid database updates this week, and they all share a theme: fewer nasty surprises.

First, **[PITR Immutability for Azure Database for PostgreSQL is in public preview](https://azure.microsoft.com/updates?id=582185)**. Your point-in-time recovery backups can now be locked so they cannot be deleted or modified during the configured retention window. If you have ever worked through a ransomware tabletop exercise, you know the first question is "can the attacker delete the backups too?" This closes that door for Postgres. The [backup and restore concepts page](https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore) covers how retention works.

Second, **[Azure SQL Database Hyperscale now supports up to four geo-replicas](https://azure.microsoft.com/updates?id=582195)**, generally available. That is more flexibility for disaster recovery, regional read scale-out, and migration scenarios where you want to stage a replica in the destination region before cutting over. Details are at [aka.ms/hsmultiplegeoreplicas](https://aka.ms/hsmultiplegeoreplicas).

Third, and this is the quietly useful one: **[Major version upgrade validation for MySQL 8.0 to 8.4 is generally available](https://azure.microsoft.com/updates?id=582067)**. Before the upgrade kicks off, Azure now checks for things 8.4 no longer supports: removed server parameters, the `mysql_native_password` authentication method, cipher settings that 8.4 rejects. Each finding comes with a severity and a recommended fix.

Here is the thing. The deadline behind this matters. **MySQL 8.0 extended support billing starts on 1 February 2027.** If you have 8.0 servers sitting around, run the validation now while it is a planning exercise rather than a billing surprise. The [upgrade guide](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/how-to-upgrade) walks through it. And while we are on MySQL, **[Azure Database for MySQL Flexible Server is now GA in India South Central](https://azure.microsoft.com/updates?id=582081)**.

## Site Recovery Catches Up With Ultra Disks

**[Azure Site Recovery now supports zone-to-zone disaster recovery for Ultra disks](https://azure.microsoft.com/updates?id=582171)**, generally available. Ultra disks are what you reach for when a workload genuinely needs the IOPS, and historically those same performance-intensive VMs were the ones you could not protect across zones with ASR. That gap is closed. If you have a mission-critical SQL or SAP box on Ultra disks that has been sitting outside your zonal DR plan with an asterisk next to it, you can remove the asterisk. The [Site Recovery what's new page](https://learn.microsoft.com/en-us/azure/site-recovery/feature-updates-whats-new#azure-site-recovery-support-for-zonal-disaster-recovery-for-ultra-disks) has the specifics.

## Foundry Grows Up: Governance for Agents

Microsoft Foundry dropped a whole cluster of updates this week, and if you squint, they are all answering the same question platform teams have been asking: "How do I let developers build agents without losing control of what those agents do and what they cost?"

- **[Cost controls for model and agent spending](https://azure.microsoft.com/updates?id=581323)** (public preview) let you set a spend or token budget on a Foundry resource or project, with alerts via Event Grid or an outright block on new requests when the threshold hits. The cool part is that it counts usage as requests run, so it can act *before* the cost shows up in Cost Management. During preview it covers Azure OpenAI model deployments, and the totals are estimates rather than reconciled against your bill, so treat it as a circuit breaker rather than an invoice.
- **[Central governance of hosted-agent outbound domains](https://azure.microsoft.com/updates?id=581328)** (public preview) uses Azure Policy to control where hosted agents are allowed to send traffic. Agent authors attach a compliant egress policy before publishing a version, and it is enforced at runtime. Egress control for agents is exactly the sort of thing security teams will ask about in the first five minutes, and now there is a real answer.
- **[Govern MCP tools with your own gateway](https://azure.microsoft.com/updates?id=581498)** (public preview) lets you route MCP tool traffic through an AI Gateway or Azure API Management endpoint you already run. The gateway applies the access controls and policies, publishes approved tools behind one endpoint, and gives you logs and traces for every tool call. If you followed the Agent 365 and APIM integration from a few weeks back, this is the Foundry-side piece of the same picture.
- **[Azure Storage permissions in Azure AI Search and Foundry IQ](https://azure.microsoft.com/updates?id=581303)** is now generally available. Search results and agent answers are filtered by what each user can actually access in storage, using ADLS Gen2 ACLs, container-level RBAC, or both. This removes a whole category of hand-rolled security filters that were easy to get subtly wrong. Worth noting: for standard Blob Storage it is container-level RBAC only, not per-blob ACLs.

There were a couple more Foundry previews as well, including [native A2A passthrough for hosted agents](https://azure.microsoft.com/updates?id=581313) and an [Azure Developer CLI extension for Document Intelligence and Content Understanding](https://azure.microsoft.com/updates?id=581318), for those of you deeper in the agent-building weeds.

## Retirement Notice: Java on Azure Functions

Only one retirement this week, but it has a familiar shape. **[Support for Java 8, 11, and 17 on Azure Functions ends on September 1, 2027](https://azure.microsoft.com/updates?id=568586)**. The apps keep running, but security updates and support stop, and the recommended path is to [upgrade your Function app to Java 25](https://go.microsoft.com/fwlink/?LinkId=2373703).

This mirrors the App Service Java retirement I covered back in October, same date and same versions. If you have Java workloads on both platforms, you now have one deadline to plan around instead of two. That is the good news. The less good news is that Java 17 going out of support is going to surprise a lot of teams who thought they were on the "safe" LTS.

## Bicep Corner: v0.49.2 and the --config Flag You Have Been Waiting For

Bicep did not ship a new release in the last seven days, but **[v0.49.2 landed in early November](https://github.com/Azure/bicep/releases/tag/v0.49.2)** and I have not covered it here yet, so let's fix that, because there is a lot of good stuff in it.

The headline for anyone running Bicep in pipelines is the new **`--config` flag on the CLI**. Instead of relying on `bicepconfig.json` discovery (which walks up the directory tree and picks the nearest one), you can now point the CLI at an explicit configuration file, and it applies to everything the command loads: the entrypoint, local modules, and `using` targets.

```shell
bicep build main.bicep --config bicepconfig.prod.json
```

Pair that with the `extends` property from v0.47 and you get a clean pattern: one shared base config, and thin environment-specific overrides that your pipeline selects explicitly.

```jsonc
// bicepconfig.prod.json
{
  "extends": "./bicepconfig.json",
  "analyzers": {
    "core": {
      "rules": {
        "no-unused-params": { "level": "error" }
      }
    }
  }
}
```

One detail worth knowing: if the file you pass to `--config` is missing, the command fails rather than silently falling back to discovery. That is the right behaviour for CI, where "quietly used the wrong config" is far worse than "failed loudly."

Other things in the release I liked:

- **New linter rules for `bicep.version` constraints**: `no-conflicting-version-constraints` (error by default) catches the case where no single Bicep version can satisfy both your entrypoint and its modules, and `no-incompatible-entrypoint-version` (warning) flags when your entrypoint allows a version a referenced file rejects. If you have been sprinkling version pins across a module library, these will save you from a confusing afternoon.
- **Force restore actually retries** now. `bicep restore --force` re-attempts recently failed modules instead of cheerfully re-reporting the old error.
- **Visualizer improvements** keep coming: collapsible modules you can expand and collapse without touching the source, registry modules that expand on demand and open their published source, and an optional setting to match your VS Code colour theme.
- A fix that **blocks `@sealed()` on resource-derived types** reached through expressions, aliases, and imports. Those previously compiled into templates that rejected every non-empty value at deployment time, which is the sort of bug you only find at the worst possible moment.
- The deployment script linter guidance now expects **Az PowerShell 15.0 as the minimum** and uses 16.2 in the snippet, so check your deployment scripts if you have been pinning older versions.

Plus a nice batch of community contributions, including a context menu option to generate snapshots for `.bicepparam` files. Thanks to everyone who keeps contributing to the project.

## What I Am Watching Next

Three things on my radar. First, how the ECMP preview handles stateful appliances and health, because that determines whether it genuinely replaces the load balancer pattern or just complements it. Second, whether the Foundry governance pieces (cost controls, egress policy, gateway-routed MCP) get bundled into a coherent landing zone story, because right now they are four separate previews that clearly want to be one platform capability. And third, how fast IPv6 for Storage moves to GA now that it is lit up in every public region.

## Wrapping Up

This week was about guardrails that do not get in the way: route tables that scale sideways, backups that cannot be tampered with, upgrades that tell you what will break before it breaks, and agents that run inside a budget and a network boundary someone actually defined. None of it is flashy, and all of it is the sort of thing you are grateful for at 2am.

If you only act on one thing, run the MySQL 8.0 to 8.4 validation on any servers you still have on 8.0. February 2027 is closer than it looks, and this is the rare upgrade where Azure will tell you exactly what to fix in advance.

What caught your eye first - ECMP routing, IPv6 on Storage, or the Foundry cost controls that might finally stop an agent from eating your budget before you notice?
