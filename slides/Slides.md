---
marp: true
theme: custom-default
footer: 'https://chris-ayers.com'
---

<div class="columns">
<div>

# Resilient by Design

## Chris Ayers

Principal Software Engineer
Azure EngOps AzRel
Microsoft

</div>
<div>

![Azure workload architecture](./img/arch.png)

</div>
</div>

---

![bg left:40%](./img/portrait.png)

## Chris Ayers

_Principal Software Engineer_  
_Azure EngOps AzRel_  
_Microsoft_

<i class="fa-brands fa-bluesky"></i> BlueSky: [@chris-ayers.com](https://bsky.app/profile/chris-ayers.com)
<i class="fa-brands fa-linkedin"></i> LinkedIn: - [chris\-l\-ayers](https://linkedin.com/in/chris-l-ayers/)
<i class="fa fa-window-maximize"></i> Blog: [https://chris-ayers\.com/](https://chris-ayers.com/)
<i class="fa-brands fa-github"></i> GitHub: [Codebytes](https://github.com/codebytes)
<i class="fa-brands fa-mastodon"></i> Mastodon: [@Chrisayers@hachyderm.io](https://hachyderm.io/@Chrisayers)
~~<i class="fa-brands fa-twitter"></i> Twitter: @Chris_L_Ayers~~

---

<!-- _class: statement -->

# Reliability

![bg right:65%](./img/sb-reliability.jpg)

---

# Why Reliability Matters

- Failures are inevitable in distributed systems
- They cost revenue, reputation, and customer trust
- A reliable system keeps serving users when things go wrong

---

# Reliability: Resilient, Recoverable, Available

| Property | What it means | Example |
| --- | --- | --- |
| **Resilient** | Keeps working through a fault, at full or reduced function | A zone fails and traffic shifts to the other two |
| **Recoverable** | Restored within an agreed time and data loss when a fault is too big to absorb | A region fails and you fail over to a second one |
| **Available** | Users can reach it, at the promised quality, when promised | Checkout succeeds for 99.95% of requests this month |

You build the first two. Availability is the result users see.

<!--
These three definitions come from the Well-Architected Framework reliability design principles. Resilient and recoverable are properties you design and build; available is the outcome users experience when both work.
"Agreed time and data loss" are the recovery targets RTO and RPO, defined in Layer 1.
Source: https://learn.microsoft.com/azure/well-architected/reliability/principles
-->

---

<!-- _class: statement -->

# <!-- fit --> FAILURE IS ALWAYS AN OPTION

---

<style scoped>
table { display: table; }
tr { display: table-row; }
td, th { display: table-cell; }
table {
  width: 100%;
}
</style>

# Reliability Levels

| Level       | Monthly downtime  | Annual downtime | Cost  |
| ----------- | ----------------- | --------------- | ----- |
| **99.9%**   | 43.8 minutes      | 8.75 hours      | $     |
| **99.95%**  | 21.9 minutes      | 4.375 hours     | $$    |
| **99.99%**  | 4.38 minutes      | 52.6 minutes    | $$$   |
| **99.995%** | 2.19 minutes      | 26.3 minutes    | $$$$  |
| **99.999%** | 26 seconds        | 5.25 minutes    | $$$$$ |

Source: [uptime.is](https://uptime.is/five-nines)

---

<!-- _footer: "" -->
<!-- _backgroundColor: black -->

![bg fit](./img/one-does-not-simply.jpg)

---

# Azure Well-Architected Framework

- Microsoft's guidance for designing and reviewing Azure workloads
- Five pillars: **Reliability**, Security, Cost Optimization, Operational Excellence, Performance Efficiency
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
 
![bg right:45% fit 90% Pillar guidance covers trade-offs, recommendation guides, and checklists; people bring consulting and workload-facing roles](./img/waf-overview.drawio.svg)

---

# Reliability Design Principles

| WAF principle | In practice |
|---------------|-------------|
| **Design for business requirements** | Set targets per flow; know platform SLAs and limits |
| **Design for resilience** | Separate critical from degradable components; isolate faults; remove single points of failure |
| **Design for recovery** | Tested recovery plans, trusted backups, automated self-healing |
| **Design for operations** | Observe the workload, deploy safely, and test failure on purpose |
| **Keep it simple** | Add only the components your targets need |

[Reliability design principles](https://learn.microsoft.com/en-us/azure/well-architected/reliability/principles)

---

# The Reliability Journey

<style scoped>
section { padding-block: 35px; }
</style>

<!-- _footer: "" -->

![w:1100px center Six connected reliability layers, from requirements to scale and acceleration, with each layer's practices alongside it](./img/layers-roadmap.drawio.svg)

---

<!-- _class: divider -->

# Layer 1 of 6: Requirements

## Decide how reliable each flow needs to be

**In this layer**: SLOs & error budgets · composite SLA · RTO/RPO · flow criticality · trade-offs

---

# How Do We Measure Reliability?

![bg right:30% fit](./img/sla-slo-sli.png)

| | Definition | Example |
|-----|-----------|--------|
| **SLI** | A measurement of what users experience | API success rate per request |
| **SLO** | Target for an SLI over a window | 99.95% successful responses over 30 days |
| **Error budget** | 1 − SLO: the failure you can spend | 0.05% of eligible requests |
| **SLA** | Contract with penalties | 99.9% monthly, with service credits |

<!--
Keep the budget in the SLI's units. A request-based SLO does not imply a
fixed number of downtime minutes. Count final logical operations, not each
internal retry, and agree on eligibility before measuring the denominator.
Source: https://learn.microsoft.com/en-us/azure/well-architected/reliability/metrics
-->

---

# Composite SLA

![w:1120px center Serial dependencies multiply down to 99.92 percent while two parallel regions combine to 99.999975 percent](./img/composite-sla.svg)

---

# RPO and RTO

![w:1120px center RPO spans the data at risk before a disaster and RTO spans the downtime after it](./img/rpo-rto.svg)

---

# User Flow Criticality Map

![w:1120px center Critical, important, and non-critical flows with their SLO and RTO targets](./img/user-flow-criticality.svg)

Rate every user and system flow · set SLOs and RTO/RPO **per flow**, not per system

---

<!-- _footer: "" -->
<!-- _backgroundColor: black -->

![bg fit](img/tradeoff-cost.jpg)

---

# Reliability Trade-Offs with Other Pillars

![w:1120px center For each of the other four pillars, what more reliability costs and what less reliability buys](./img/reliability-tradeoffs.svg)

---

<!-- _class: divider -->

# Layer 2 of 6: Architecture

## Design so that a failure stays small

**In this layer**: Dependency mapping · async messaging · FMA · deployment stamps · active-active · DR strategy

---

# Dependency Management

- Identify all **upstream** and **downstream** dependencies
- Document each dependency's **SLA and failure modes**
- Classify each one as **strong** or **weak**:

| Class | Meaning | Design response |
|-------|---------|-----------------|
| **Strong** | The flow cannot work without it | Match its redundancy; count it in the composite SLA |
| **Weak** | The flow degrades but continues | Cache, queue, or fall back; never block on it |

---

# Dependency Map & SLA Impact

![w:1120px center A workload and its dependencies with their SLAs; the third-party API is the weakest link](./img/dependency-map.svg)

---

# Decouple Dependencies with Async Messaging

![w:1120px center Queue-based load leveling, publisher and subscriber, competing consumers, and saga patterns](./img/async-patterns.svg)

---

# Failure Mode Analysis (FMA)

<div class="columns">
<div>

## Find the failure modes

- Walk each critical flow and ask what breaks if each component fails
- Separate **failures** (need intervention) from **errors** (expected)
- Treat **read** and **write** failures separately
- Rank by user impact and blast radius

</div>
<div>

## Decide the response

- Degrade or fall back instead of failing the whole flow
- Add the signal that detects it
- Automate failover and replication where you can
- [Failure mode examples](https://learn.microsoft.com/en-us/azure/well-architected/reliability/failure-mode-analysis#example)

</div>
</div>

---

# FMA: Failure vs. Error

<style scoped>
section { padding-block: 35px; }
</style>

![w:950px center](./img/fma-flow.drawio.svg)

---

# Single Points of Failure (SPOFs)

<div class="columns">
<div>

## Where they hide

- One component whose failure stops a critical flow
- Infrastructure, data, code paths, and people or process
- The dependency map and FMA are where you find them

</div>
<div>

## How to remove them

- Redundancy across zones and instances
- Load balancing and partitioning
- Automated failover runbooks
- Leader election for singleton workers
- **Delete protection** with Azure resource locks

</div>
</div>

---

# Limit the Blast Radius with Deployment Stamps

![w:1120px center Global routing sends traffic to three independent stamps; an outage in one stamp leaves tenants on the others unaffected](./img/deployment-stamps.svg)

- Each [stamp](https://learn.microsoft.com/en-us/azure/architecture/patterns/deployment-stamp) is an independent copy of the full stack for a subset of tenants
- An outage or a bad release stays inside one stamp
- The cost is tenant placement, cross-stamp routing, and cross-stamp reporting

<!--
Stamps (also called scale units or cells) run and deploy independently, so an
outage or a bad release stays inside one stamp. They also give you deployment
rings for safe rollout. Deploy at least two and define them as code.
Source: https://learn.microsoft.com/en-us/azure/architecture/patterns/deployment-stamp
-->

---

# Stamps or Geodes: Who Serves Each Request?

| | Deployment stamps | Geodes |
| --- | --- | --- |
| **Routing** | Each tenant is assigned to one stamp | Any region can serve any request |
| **Data** | Separate in each stamp | Geo-replicated across all regions |
| **When one fails** | Its tenants are affected; the rest are not | Traffic moves to the remaining regions |
| **You accept** | Tenant placement and moves; cross-stamp reporting | Replication lag and concurrent writes |

The two can be combined: geodes for the global entry tier, stamps behind it.

Sharding applies the stamp idea to data alone: each shard holds a subset of tenants.

<!--
Stamps limit how many users a failure reaches. Geodes let users route around a
failed region, which needs a data store built for multi-region writes, such as
Azure Cosmos DB, and an application that tolerates replication lag.
Sources:
https://learn.microsoft.com/en-us/azure/architecture/patterns/deployment-stamp
https://learn.microsoft.com/en-us/azure/architecture/patterns/geodes
-->

---

# Active-Active vs. Active-Passive

![w:1120px center In active-active, Front Door sends traffic to two active regions that replicate data both ways; in active-passive, traffic goes to the primary and a standby region takes over on failover](./img/active-active-passive.svg)

- **Active-active**: Lowest RTO; size each region for full load and handle write conflicts
- **Active-passive**: Simpler data; failover takes time and has to be tested

---

# Disaster Recovery Strategies

![w:1120px center Backup and restore, pilot light, warm standby, and multi-site active, from lower cost to lower RTO](./img/dr-strategies.svg)

---

<!-- _class: divider -->

# Layer 3 of 6: Infrastructure / Platform

## Know what Azure provides and what you configure

**In this layer**: Regions · availability zones · data replication · backup & recovery · scaling headroom

---

# Shared Responsibility for Reliability

![w:1120px center A matrix of reliability responsibilities across IaaS, PaaS, and SaaS: workload design is always yours, platform capabilities are shared on PaaS, and hosts and datacenters are always Microsoft](./img/shared-responsibility-reliability.svg)

**Shared** means Azure provides the capability and you enable, configure, and test it.

<!--
This matrix adapts the familiar shared responsibility model to reliability. It
is a simplification: the split varies by service, so check each service's
reliability guide.
Microsoft Learn describes three levels: core platform reliability, which
Microsoft owns; resilience-enhancing capabilities such as availability zones,
geo-replication, and backup, which Azure provides and you choose and configure;
and your applications, which you design, test, and operate.
Most gaps are in the shared cells: the feature exists but was never turned on,
or was turned on and never tested. A service SLA covers the platform, not the
workload you build on it.
Source: https://learn.microsoft.com/en-us/azure/reliability/concept-shared-responsibility
-->

---

# Azure Regions and Regional Strategy

<div class="columns">
<div>

## Choosing a region

- **Latency**: Proximity to users
- **Compliance**: Data residency, sovereignty
- **Service availability**: Not all services in all regions
- **Cost**: Pricing varies by region

</div>
<div>

## Going multi-region

| Factor | Impact on design |
|--------|------------------|
| **Region pairs** | Sequential updates, prioritized recovery |
| **Non-paired** | Flexible, but plan your own DR |
| **Sovereign clouds** | Isolated (Gov, China) |
| **Distance** | Affects replication lag and latency |

Pairing does not fail over for you: design and test it

</div>
</div>

---

# Azure Availability Zones

![w:1120px center An Azure region with three availability zones, each with one or more datacenters, connected by low-latency links](./img/availability-zones.svg)

- Each zone has independent power, cooling, and networking
- Latency between zones is low, but measure it for your workload
- Maintenance and failover behavior vary by service
- [Regions with availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-region-support)

---

# Types of Availability Zone Support

| Type | Deployment | Failover | Who manages |
|------|-----------|----------|-------------|
| **Zonal** | Pinned to one zone | You handle failover | Customer |
| **Zone-Redundant** | Spread across zones | Automatic | Microsoft |
| **Zone-Resilient** | Zonal or zone-redundant | Survives zone outage | Varies |
| **Non-Zonal (Regional)** | No zone affinity | Service-dependent | Service-dependent |

- [Zone support by service](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-service-support)

---

# Zonal: You Handle a Zone Failure

![w:1120px center A load balancer over a VM and disk pinned to each of three zones; zone 2 is down, and detecting, redirecting, and protecting data are all yours](./img/zonal.svg)

- **Examples**: VMs, managed disks, and any service you pin to one zone
- One zonal resource is not zone-resilient; you build the resilience across zones

---

# Zone-Redundant: Azure Handles a Zone Failure

![w:1120px center One endpoint over one zone-redundant resource with a replica per zone; zone 2 is down, and Azure detects, redirects, and has already replicated the data](./img/zone-redundant.svg)

- **Examples**: Azure SQL Database, Storage with ZRS, App Service, Cosmos DB
- Your part: clients see dropped connections during failover, so retry

---

# Data-Tier Resilience: Zones and Regions

| Service | Within a region | Across regions | You still decide |
|---------|-----------------|----------------|------------------|
| **Azure SQL Database** | Zone redundancy | Failover groups (async) | Failover policy; data loss |
| **Azure Database for PostgreSQL** | Zone-redundant HA | Read replica (async) | When to promote |
| **Azure HorizonDB** | Zone-redundant storage; add a reader node | Geo-redundant backup | Node count; restore time |
| **Azure Cosmos DB** | Zone redundancy | Multi-region reads or writes | Consistency; conflicts |
| **Azure Managed Redis** | Zone redundancy | Active geo-replication | Cold-cache behavior |
| **Azure Storage** | ZRS | GRS / GZRS | When to fail over |

<!--
Zone redundancy is synchronous and normally loses no data in a zone failure.
Cross-region replication is asynchronous for these services, so a regional
failover can lose recent writes; size that against the flow's RPO.
SQL failover groups build on active geo-replication and give a listener endpoint
that follows the primary. Secondaries of non-Hyperscale databases do not get
zone redundancy by default; enable it after creating the group. Hyperscale
secondaries inherit the primary's setting.
PostgreSQL flexible server: zone-redundant HA keeps a synchronous standby in
another zone (RPO 0). Cross-region read replicas are asynchronous, lag is
typically minutes, and a promoted replica does not have HA until you enable it.
Use virtual endpoints so connection strings survive promotion.
HorizonDB (GA November 2026): PostgreSQL-compatible with shared zone-redundant
storage, so committed data survives a zone loss even with one node. Compute is
not redundant by default: add at least one reader node and choose ZoneRedundant.
There are no cross-region reader nodes; regional DR is geo-redundant backup and
restore, which can be up to an hour behind.
Cosmos DB configures zone redundancy per region. Multi-region writes replicate
asynchronously; unreplicated writes surface in the conflict feed.
Sources:
https://learn.microsoft.com/en-us/azure/reliability/reliability-sql-database
https://learn.microsoft.com/en-us/azure/reliability/reliability-database-postgresql
https://learn.microsoft.com/en-us/azure/reliability/reliability-horizondb
https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db
https://learn.microsoft.com/en-us/azure/reliability/reliability-managed-redis
-->

---

# Replication Is Not Backup

| Need | Service | Turn on |
|------|---------|---------|
| **Restore a PaaS database** | Built-in automated backups | Point-in-time restore; geo-redundant backup storage |
| **Restore VMs, files, and databases on VMs** | [Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-overview) | Soft delete, immutable vault, Cross Region Restore |
| **Recover blobs after deletion or overwrite** | [Blob data protection](https://learn.microsoft.com/en-us/azure/storage/blobs/data-protection-overview) | Soft delete, versioning, point-in-time restore |
| **Fail VMs over to another zone or region** | [Azure Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview) | Recovery plans; regular test failovers |

Replication copies deletions and corruption too. Test restores on a schedule and time them against your RTO.

<!--
Replication protects against losing a zone or region. It does not protect against
a bad deployment, a dropped table, or ransomware, because the damage replicates.
Azure Backup: soft delete keeps deleted backup data for 14 to 180 days and is on
by default in public regions. Immutable vaults block deletion and retention
reduction until expiry. Cross Region Restore needs a GRS vault and restores into
the paired region; secondary-region RPO for VM backups can be up to 36 hours.
Site Recovery replicates VMs zone to zone or region to region. A test failover
does not affect production or ongoing replication, so there is no reason not to
run one regularly. Recovery plans sequence multi-tier failover.
Sources:
https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview
https://learn.microsoft.com/en-us/azure/backup/backup-create-recovery-services-vault
https://learn.microsoft.com/en-us/azure/reliability/reliability-site-recovery
https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure
-->

---

# Scaling Strategies

![w:1120px center Scale up to a bigger instance or scale out to more instances, with autoscale triggers](./img/scaling-strategies.svg)

---

# Zone Loss: 105% of Capacity Required

![w:1120px center Required capacity per zone rises from 70 percent with three zones to 105 percent on two survivors](./img/zone-loss.svg)

<!--
Capacity after a zone loss: 70% x 3 / 2 = 105% required capacity, before retries.
This is an illustrative equal-capacity, evenly distributed, linear-load model,
not a measurement or an Azure guarantee. 105% means demand exceeds capacity,
not that measured CPU exceeds 100%.
For N equal units losing f units, survivor utilization is baseline x N/(N-f).
Three zones at 50% would reach 75% on the two survivors under those assumptions.
Actual headroom must cover skew, scaling lag, connection setup, and cache warm-up.
This adds a failure-capacity example to the existing scaling discussion.
Source: https://learn.microsoft.com/en-us/azure/well-architected/reliability/scaling
-->

---

<!-- _class: divider -->

# Layer 4 of 6: Software / Workload

## Write code that expects its dependencies to fail

**In this layer**: Retry · throttling · idempotency · circuit breaker · bulkhead · health checks

---

# Resilience Patterns

| Pattern | Problem it solves | Watch for |
| --- | --- | --- |
| **Timeout** | Calls hang on a slow dependency | Fit the end-to-end deadline |
| **Retry** | Transient faults | Backoff and jitter; cap attempts |
| **Circuit breaker** | A failing dependency cascades | Trip on errors or latency |
| **Bulkhead** | One consumer exhausts a shared pool | Separate pools and queues |
| **Dead-letter queue** | Bad messages block the queue | Monitor, alert, and replay |
| **Throttling** | Overload and noisy neighbors | Shed low-priority work first |
| **Fallback** | One failed feature breaks the rest | Feature flags; serve cached data |

<!--
Do not default to a timeout below expected p95 latency: that can manufacture
failures and extra load. Choose a tolerated false-timeout rate from measured
latency, then budget all attempts and waits within the caller's deadline.
The June 2026 WAF guide organizes throttling into four boundary types and
14 practices. The patterns themselves, including jitter and bulkheads, are
established techniques rather than newly introduced Azure service features.
Sources:
https://learn.microsoft.com/en-us/azure/well-architected/whats-new
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/handle-transient-faults
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling
-->

---

# Three Retry Layers Can Make 27 Attempts

![w:1120px center Three attempts at each of three nested layers can send 27 calls to the dependency](./img/retry-amplification.svg)

- Check what the SDK already retries before adding a library, mesh, or gateway retry
- If more than one layer retries, share one attempt budget and one deadline

<!--
Each three includes the initial attempt plus two retries. This is the worst
case when nested attempts all exhaust, before any additional fan-out.
Choose one retry owner for each dependency interaction. Inspect SDK defaults
before adding a resilience library, service-mesh retry, or gateway retry.
If multiple layers retry, coordinate an aggregate attempt budget and propagate
the same deadline. An outer timeout alone does not cancel downstream work.
Source: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/handle-transient-faults
-->

---

# Throttling Belongs Along the Whole Path

![w:1120px center Ingress, internal, and egress limits sit between the caller and the dependency, and state-aware limits tighten all three](./img/throttling-boundaries.svg)

- A gateway limit alone misses internal callers, fan-out, and outbound calls
- Limit what saturates: request rate, concurrency, cost, or queue depth

<!--
The new WAF guide identifies these four types. Gateway-only throttling misses
internal callers, fan-out, shared pools, and outbound dependencies.
Define user limits for fairness and service limits for shared capacity.
Match the limiter to what saturates: request rate, concurrency, operation cost,
or queue depth. A per-replica limit is not an aggregate dependency budget:
50 calls/s on each of ten replicas can admit 500 calls/s.
Keep remote accounting off the critical path where possible, with bounded
last-known-good decisions, explicit fallback behavior, and alerts.
State-aware policies can protect in-flight transactions, degrade optional
features, and shed low-priority work before capacity collapses. Keep integrity
and authorization checks intact. Throttling does not replace DDoS protection.
The guide's four adoption levels group TP-1–4, TP-5–7, TP-8–11, and TP-12–14.
These are separate from the broader five-level Reliability maturity model.
Source: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling
-->

---

# Four Checks Before Any Retry

| Check | Decide |
| --- | --- |
| **Transient?** | Follow this dependency's error code and retry guidance |
| **Safe?** | Confirm idempotency, deduplication, or the previous outcome |
| **Attempts left?** | Count SDK and application attempts together |
| **Time left?** | Fit the server delay and next attempt inside the deadline |

Example: `Retry-After` is 2 s and the deadline has 1.1 s left, so fail now instead of retrying.

<!--
Never retry earlier than the service's minimum delay. Use bounded backoff and
jitter when appropriate; do not shorten Retry-After to fit an expiring request.
Return an explicit failure or use an agreed durable asynchronous flow instead.
The WAF design guide recommends HTTP 429 for caller limits and HTTP 503 for
service limits. This is guidance for your API, not a universal Azure convention.
Preserve useful downstream backpressure instead of replacing it with generic
500s. Include retry guidance only when retry is safe and intended.
Service contracts differ: Cosmos DB can return 429, Blob Storage can return
503 Server Busy or 500 Operation Timeout, and Service Bus uses AMQP exceptions.
A timeout after a write does not prove it failed; reconcile before repeating
the side effect. Holding threads or unbounded queued retries can worsen overload.
Sources:
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/handle-transient-faults
-->

---

# Make Retries Safe with Idempotency

| Technique | How it works |
|-----------|--------------|
| **Idempotency key** | Client sends a stable operation ID; the service returns the earlier result on a repeat |
| **Idempotent writes** | Set or upsert a value instead of incrementing or appending |
| **Conditional writes** | An ETag with `If-Match` rejects an update based on stale state |
| **Idempotent consumer** | Record the message ID in the same transaction as the business change |
| **Duplicate detection** | Service Bus drops resends with the same `MessageId` inside a time window |

**At-least-once delivery + idempotent consumer = effectively-once processing.**

<!--
Retries and at-least-once delivery both create duplicates: a producer resends
after a lost acknowledgment, or a consumer finishes the work and crashes before
completing the message. Exactly-once delivery is impractical across a
distributed system, so make repeated processing harmless instead.
Use a key that identifies the logical operation and survives redelivery, such
as MessageId or a business ID. Do not use CorrelationId, which groups related
messages. Propagate the key to downstream calls.
Service Bus duplicate detection covers send-side retries inside its window on
Standard and Premium; it does not replace idempotent consumer logic.
Sources:
https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer
https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-message-loss-and-duplicates
-->

---

# Transactional Outbox: Save and Publish Together

![w:1120px center With a dual write the order is saved but the publish fails and the event is lost; with an outbox the order and message are saved in one transaction and a relay publishes to the broker](./img/outbox.svg)

- Write the business change and the outgoing message in **one database transaction**
- A relay publishes from the [outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) at least once, so consumers must be idempotent

<!--
Idempotency makes a repeated message harmless. The outbox covers the opposite
case: the database write succeeds and the publish never happens, because of a
network error, a broker outage, or a host failure between the two steps.
On Azure: Cosmos DB transactional batch plus the change feed as the relay, or a
relational outbox table with a polling worker. Service Bus duplicate detection
helps but only inside its window. Monitor the relay backlog and alert when it
stops shrinking. Libraries such as NServiceBus and MassTransit include an outbox.
Source: https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos
-->

---

# Circuit Breaker State Machine

![w:1120px center Closed passes calls; failures open the breaker; after a timeout it goes half-open; a successful probe closes it and a failed probe opens it again](./img/circuit-breaker.svg)

Scope each breaker to one dependency, and trip on latency as well as errors.

<!--
Closed: calls pass and failures are counted. Open: calls fail immediately, which
gives the dependency room to recover and frees the caller's threads.
Half-open: a limited number of trial calls decide whether to close or reopen.
A breaker shared across dependencies blocks healthy traffic along with the bad.
Source: https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker
-->

---

# Recovery Needs a Rate Limit Too

![w:1120px center Recovery moves from open, through a few trial calls, to a gradual traffic ramp that advances only while latency and saturation stay safe](./img/controlled-recovery.svg)

Do not release new work, retries, backlog, and cache fills all at once.

<!--
Ramp percentages are illustrative shares of a measured safe dependency budget,
not WAF-prescribed thresholds. Advance only while latency, saturation, errors,
and queue age remain acceptable; pause or reopen the circuit on regression.
Scope the breaker to the affected dependency so healthy traffic can continue.
New work and queued retries must share the same safe concurrency/rate budget.
Cache hits are not spare capacity: a 99% to 0% hit-rate drop means 100 times as
many origin calls in a simple one-lookup-per-request model, before retries.
Recheck deadlines before dispatch. Drop only explicitly discardable,
recomputable work; do not discard accepted orders to make a queue look healthy.
Source: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling
Practices: TP-5, TP-7, TP-8, and TP-12.
-->

---

# Bulkheads: Isolate Resources Inside a Service

![w:1120px center With one shared connection pool a heavy Reports workload exhausts it and Checkout and Search fail too; with a pool per consumer only Reports is affected](./img/bulkhead.svg)

- A [bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead) gives each consumer its own pool of connections, threads, or compute
- Size each pool for its own load, and reject or queue work when it is full

<!--
Stamps isolate whole deployments. Bulkheads apply the same idea inside one
service, so a slow dependency or a heavy consumer cannot take every resource.
Examples: a separate HttpClient connection limit per downstream service,
separate queues and consumers per workload, separate node pools in AKS.
Source: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead
-->

---

# Health Endpoints: Liveness Is Not Readiness

| Probe | Question | Checks | On failure |
|-------|----------|--------|------------|
| **Liveness** | Is the process responding? | Shallow: no dependency calls | Restart the instance |
| **Readiness** | Can it serve requests? | Deep: required dependencies, each with a timeout | Remove from load balancing |
| **Startup** | Has it finished initializing? | Initialization complete | Hold the other probes |

- A deep probe on a shared dependency can pull **every** instance at once: leave optional dependencies out
- Used by App Service Health check, Container Apps and AKS probes, Front Door, and Traffic Manager

<!--
Restarting a process does not repair a failed shared dependency, so liveness
must not call downstream services. Readiness returns 503 when a required check
fails; bound each dependency check with a timeout.
If every instance reports unhealthy, App Service does not remove them all, so a
shared-dependency outage needs application-level degradation, not instance
removal. Report degraded rather than unhealthy for non-critical dependencies.
Protect health endpoints: they can leak detail and attract denial-of-service.
Feed probe results into the health model rather than alerting on single probe
failures.
Source: https://learn.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring
-->

---

# Azure SDKs: What Is Built In, What You Add

<div class="columns">
<div>

## Built in
- **Retry**: Service-specific policies; inspect defaults
- **Timeouts**: Check each timeout's scope
- **Throttling**: Service-specific errors and delay hints
- **Idempotency**: Only where explicitly supported

</div>
<div>

## Yours to add
- **Circuit breaking**: Polly or another resilience library
- **Connection reuse**: Clients are thread-safe; share them
- **Backpressure**: Bounded channels, fail fast
- **Observability**: Correlate traces, log retries

</div>
</div>

<!--
An SDK is not a complete business-level resilience policy. You still own the
overall deadline, cancellation, idempotency, and aggregate concurrency budget.
For example, Blob .NET documents defaults of five retries and 100 seconds per
network operation. Neither value is an end-to-end latency guarantee.
Service Bus .NET may already have exhausted transient retries before surfacing
an exception. Inspect Reason and IsTransient rather than blindly retrying again.
Cosmos SDK retries can mask internal 429s: monitor final operation latency and
partition-level pressure as well as application exception counts.
Sources:
https://learn.microsoft.com/en-us/azure/storage/blobs/storage-retry-policy
https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-exceptions-latest
https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-request-rate-too-large
-->

---

# Aspire: This Layer as Service Defaults

One call, `builder.AddServiceDefaults()`, applies these patterns to every .NET service:

| Default | What you get | Check before production |
| --- | --- | --- |
| **HTTP resilience** | Timeouts, 3 retries with jitter, circuit breaker, concurrency limit | Retries include POST; turn off for unsafe methods |
| **Health endpoints** | `/health` for readiness, `/alive` for liveness | Mapped only in development by default |
| **Telemetry** | OpenTelemetry logs, metrics, and traces | Point the exporter at your backend |
| **Service discovery** | Call services by name instead of fixed URLs | Endpoints come from configuration |

<!--
The service defaults project is plain code in your solution, so read it and
change it. It adds the standard resilience handler from
Microsoft.Extensions.Http.Resilience to every HttpClient: a concurrency limiter
(1,000 permits), a 30 second total timeout, 3 retries with exponential backoff
and jitter starting at 2 seconds, a circuit breaker (10% failure ratio over 30
seconds, minimum 100 requests, 5 second break), and a 10 second attempt timeout.
It honors Retry-After. It retries every HTTP method unless you call
DisableForUnsafeHttpMethods, which matters for the idempotency slide.
The template maps the health endpoints only in development because exposing
them has security implications; map them deliberately for your probes.
You can use service defaults without the Aspire AppHost.
Sources:
https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience
https://learn.microsoft.com/en-us/dotnet/core/diagnostics/observability-with-otel
https://aspire.dev
-->

---

<!-- _class: divider -->

# Layer 5 of 6: Operations & Observability

## Detect problems fast, respond, and learn from them

**In this layer**: Telemetry · health models · error budgets · deployment · testing · incidents

---

# Telemetry First: Instrument with OpenTelemetry

![w:1120px center Services with the OpenTelemetry SDK send traces, metrics, and logs over OTLP to Azure Monitor, which feeds the health model, alerts, and dashboards](./img/telemetry-pipeline.svg)

| Signal | Question it answers | Reliability use |
| --- | --- | --- |
| **Traces** | Where did this request slow down or fail? | Follow a flow across services |
| **Metrics** | How many, how fast, how often? | SLIs, burn rate, saturation |
| **Logs** | What exactly happened? | Diagnosis, joined to traces by trace ID |

<!--
Everything else in this layer depends on telemetry: the health model, burn-rate
alerts, deployment health gates, and chaos experiments all read these signals.
OpenTelemetry is vendor-neutral, so the same instrumentation works with Azure
Monitor, Grafana, or another backend. On Azure, use the Azure Monitor
OpenTelemetry Distro or export OTLP through a Collector.
Propagate trace context through queues and background work, not only HTTP, and
record retries, throttling responses, and circuit breaker state so that
successful retries do not hide dependency pressure.
Sources:
https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable
https://learn.microsoft.com/en-us/azure/well-architected/reliability/monitoring
-->

---

# Model Health Around User Flows

![w:1120px center Signals feed a health model of flows and components that reports healthy, degraded, or unhealthy and drives the response](./img/health-model.svg)

- Start from critical flows, then map the components and dependencies behind them
- Define **Healthy**, **Degraded**, and **Unhealthy** from SLO-based signals
- Alert when a flow changes state, not on every component metric
- [Health modeling design guide](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/health-modeling) · [Azure Monitor health models](https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/overview)

<!--
A health model separates monitoring data from alert rules: many signals roll up
into one state per entity, so responders see that the payment flow is degraded
rather than a queue-depth threshold. Signals are evidence, not outcomes; healthy
infrastructure metrics do not prove a customer journey works, and missing
telemetry is a monitoring gap, not a healthy state.
Model only dependencies that affect the parent outcome. An optional reporting
component should not make the ordering flow unhealthy.
Azure Monitor health models add an Unknown state and count only Unhealthy time
as downtime against a health objective. Deploy the model in a different region
and subscription from the workload it watches.
Sources:
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/health-modeling
https://learn.microsoft.com/en-us/azure/azure-monitor/health-models/concepts
-->

---

# Metrics & Error Budgets

| Concept | Definition | Example |
|---------|----------------------|---------|
| **Availability SLI** | Successful requests / total requests | 99,950 / 100,000 = 99.95% |
| **Latency SLI** | % of requests under threshold | 95% < 250 ms (p95), 99% < 400 ms |
| **Error budget** | 1 − SLO | SLO 99.95% → 0.05% budget |
| **Burn rate** | Bad-request fraction / (1 − SLO) | 0.1% / 0.05% = 2× burn |
| **MTTR** | Average time to restore | Should trend down |

- Burn rate **above 4×** for an hour: Freeze deploys and review
- Burn rate **2×** sustained: Reduce change volume
- Burn rate **below 1×**: Carry on; spend budget on chaos tests

<!--
The listed alert thresholds/actions are illustrative, not universal WAF rules.
Calibrate observation windows and actions to the workload's SLO and risk.
Use consistent eligible logical operations for the bad-request fraction.
Correlate attempts, delays, and policy versions with final user outcomes:
successful retries can mask dependency pressure while increasing tail latency.
Source: https://learn.microsoft.com/en-us/azure/well-architected/reliability/monitoring
-->

---

# Error Budget Burn-Down

![w:900px center](./img/burn-rate.drawio.svg)

---

# Safe Deployment Practices

![w:1120px center Blue-green, canary, and progressive rollout with health gates at every stage](./img/safe-deployment.svg)

---

# Validating Resilience

![w:1120px center A matrix of load against injected failure: baseline, load testing, chaos engineering, and the two combined](./img/validation-matrix.svg)

Start with **critical flows** · define **abort conditions** · run **game days** · track findings

<!--
Load testing alone shows capacity limits and whether autoscaling keeps up, using
production-like user patterns and data volumes. Chaos engineering alone shows
how the workload behaves when a zone, dependency, or credential fails, in a
controlled environment with a known rollback.
The top-right cell is where real incidents live: a failure while the system is
busy. The next slide gives a worked experiment for it.
Start small with critical paths, agree abort conditions before injecting
anything, rehearse the response as a cross-team game day, and evolve the tests
as the architecture changes.
-->

---

# Combine Load and Failure Tests

| Experiment | Example setup or acceptance criterion |
|------------|---------------------------------------|
| **Baseline** | Three equal test instances near 50% capacity |
| **Inject** | Remove one instance; make a controlled dependency return 429 |
| **Bound work** | At most 2 total attempts; 2 s deadline; 80 in-flight calls across replicas |
| **Protect data** | No duplicate side effects or lost acknowledged operations |
| **Recover** | Remove the fault; regain the flow SLO without a second surge |

Illustrative test values, not Azure limits or measured results.

<!--
Use an isolated test environment, representative data, a known-safe rollback,
and explicit abort conditions. A stopped instance models capacity loss; it is
not a complete simulation of every effect of an availability-zone outage.
Do not overload shared Azure resources. Use a controlled stub/proxy or supported
fault injection that matches the real dependency's contract and SDK behavior.
Calibrate the aggregate 80-call ceiling and timings to the workload. Include
initial attempts and SDK retries in the count; verify cancellation and bounds
across replicas. Set a measurable recovery target before injecting.
Observe final outcomes, p95/p99 latency, retry amplification, current limit
utilization, top callers, in-flight work, and oldest queue age during the test.
The May 2026 testing refresh emphasizes exhausted built-in mechanisms, scaling
lag, and combined tests. TP-11 recommends low-limit exercises with outage drills.
Sources:
https://learn.microsoft.com/en-us/azure/well-architected/reliability/reliability-test
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/testing
https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling
-->

---

# Incident Response & Continuous Learning

![w:1120px center Detect, triage, mitigate, communicate, and review in a continuous improvement loop](./img/incident-lifecycle.svg)

<div class="columns">
<div>

**During the incident**

- One incident commander
- Mitigate first, diagnose later
- Update stakeholders on a schedule

</div>
<div>

**After the incident**

- Blameless review within days
- Every action has an owner and a date
- Update FMA, tests, and alerts

</div>
</div>

<!--
The loop only closes if review actions get done. Track them like any other
work, and update the failure mode analysis, runbooks, alerts, and chaos tests
with what the incident showed.
Source: https://learn.microsoft.com/en-us/azure/well-architected/design-guides/incident-management
-->

---

<!-- _class: divider -->

# Layer 6 of 6: Scale & Acceleration

## Get the same result from every team

**In this layer**: Reference architectures · design guides · landing zones · AVM · APRL · review checklists

---

# A Repeatable Path: Design, Build, Assess

![w:1120px center Three repeating stages: design from proven architectures, build on landing zones and verified modules, assess with APRL and checklists, then feed findings back](./img/scale-loop.svg)

<!--
This is the whole layer on one slide. The first five layers are what one team does for one workload. This loop is how an organization gets the same result from every team without each one rediscovering it. The next three slides are the links for each stage.
-->

---

# Design: Start from Proven Architectures

<div class="columns">
<div>

## Reference architectures

- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/): Reference architectures and design patterns
- [Mission-critical workloads](https://learn.microsoft.com/en-us/azure/well-architected/mission-critical/mission-critical-overview): Design for maximum availability
- [Enterprise web app patterns](https://learn.microsoft.com/en-us/azure/architecture/web-apps/guides/enterprise-app-patterns/overview): Architecture, code, and configuration
- [Well-Architected workloads](https://learn.microsoft.com/en-us/azure/well-architected/workloads): Workload-specific guidance and trade-offs

</div>
<div>

## WAF design guides

- [Regions & availability zones](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/regions-availability-zones)
- [Handle transient faults](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/handle-transient-faults) · [Throttling](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling)
- [Background jobs](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/background-jobs)
- [Monitoring](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/monitoring) · [Health modeling](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/health-modeling)
- [Disaster recovery](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/disaster-recovery) · [Incident management](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/incident-management)

</div>
</div>

---

# Build: A Standard Foundation, Deployed as Code

| | What it is | Reliability payoff |
|---|------------|--------------------|
| **[Azure landing zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)** | Standard subscriptions, identity, network, and policy | Every workload starts behind the same guardrails |
| **[AVM](https://azure.github.io/Azure-Verified-Modules/) resource modules** | One resource in Bicep or Terraform, WAF-aligned | Fewer one-off misconfigurations |
| **AVM pattern modules** | Multi-resource architectures | The same proven topology every time |

**Review module defaults**: Set zones, monitoring, and hardening for your workload's targets.

---

# Assess: Find the Gaps Before an Outage Does

| Tool | What it checks | When to use it |
|------|----------------|----------------|
| **[APRL](https://github.com/Azure/Azure-Proactive-Resiliency-Library-v2)** | Resiliency recommendations per Azure service, with Resource Graph queries | Scan deployed resources for gaps |
| **[Azure Review Checklists](https://github.com/Azure/review-checklists)** | Community design checklists: landing zones, AKS, App Service, SQL, and more | Design reviews before deployment |
| **[Well-Architected Review](https://learn.microsoft.com/en-us/assessments/azure-architecture-review/)** | Self-assessment against the Reliability pillar | Periodic workload reviews |

---

# Reliability Maturity Model

![w:1120px center Five rising steps from level 1, get resilient, to level 5, stay resilient; each level builds on the one before](./img/maturity-model.svg)

Find your **current level**, then plan the next step · [Reliability maturity model](https://learn.microsoft.com/en-us/azure/well-architected/reliability/maturity-model)

---

# Key Takeaways

| Layer | Takeaway |
| --- | --- |
| **1. Requirements** | Set SLOs and recovery targets per flow, not per system |
| **2. Architecture** | Map dependencies and contain failures before they spread |
| **3. Infrastructure** | Choose zones and regions on purpose; replication is not backup |
| **4. Software** | One retry owner, idempotent writes, limits along the whole path |
| **5. Operations** | Instrument first, alert on burn rate, test load and failure together |
| **6. Scale** | Start from proven designs, deploy as code, assess regularly |

---

<!-- _class: statement -->

# Questions?

![bg right:45%](./img/questions.jpg)

---

# Thank You!

<div class="columns">
<div>

## Links

- [These slides](https://chris-ayers.com/azure-resiliency/) and [their source](https://github.com/codebytes/azure-resiliency)
- [WAF reliability pillar](https://learn.microsoft.com/en-us/azure/well-architected/reliability/)
- [Reliability design patterns](https://learn.microsoft.com/en-us/azure/well-architected/reliability/design-patterns)
- [Reliability guides by service](https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance)
- [Throttling design guide](https://learn.microsoft.com/en-us/azure/well-architected/design-guides/throttling)
- [Well-Architected Review](https://learn.microsoft.com/en-us/assessments/azure-architecture-review/)
- [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/) and [APRL](https://azure.github.io/Azure-Proactive-Resiliency-Library-v2/)

</div>
<div>

## Chris Ayers

_Principal Software Engineer_
_Azure EngOps AzRel_
_Microsoft_

<i class="fa-brands fa-bluesky"></i> BlueSky: [@chris-ayers.com](https://bsky.app/profile/chris-ayers.com)  
<i class="fa-brands fa-linkedin"></i> LinkedIn: - [chris\-l\-ayers](https://linkedin.com/in/chris-l-ayers/)  
<i class="fa fa-window-maximize"></i> Blog: [https://chris-ayers\.com/](https://chris-ayers.com/)  
<i class="fa-brands fa-github"></i> GitHub: [Codebytes](https://github.com/codebytes)  
<i class="fa-brands fa-mastodon"></i> Mastodon: [@Chrisayers@hachyderm.io](https://hachyderm.io/@Chrisayers)
~~<i class="fa-brands fa-twitter"></i> Twitter: [@Chris_L_Ayers](https://twitter.com/Chris_L_Ayers)~~  

</div>

</div>