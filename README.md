# Clustarr

**License:** MIT | **Status:** RFC / Planning | **Upstream:** [Seerr](https://github.com/seerr-team/seerr)



**Distributed Media Request & Storage Orchestration for Self-Hosted Media Clusters.**

**Clustarr** is an open-source fork of [Seerr](https://github.com) designed for friend groups and communities who share their self-hosted **Plex** and **Jellyfin** libraries. Instead of forcing every server owner to download and store duplicate copies of the same movies and TV shows, Clustarr connects multiple independent **Sonarr** and **Radarr** instances into a single, load-balanced storage cluster.

> **Looking for Developers & Maintainers:** I am a self-hosting enthusiast—not a software developer—who came up with this architecture to solve a real problem for my friend group. I’m sharing this proposal to gather community feedback and **connect with developers interested in building or maintaining Clustarr**. I’m happy to help with product design, documentation, and real-world cluster testing!

---

## How It Works

Turn five isolated 10 TB home servers into a single, unified 50 TB shared media library without merging physical hardware or giving up server ownership.

```text
                      ┌─────────────────────────┐
                      │      Friend Group       │
                      │   (Plex / Jellyfin)     │
                      └────────────┬────────────┘
                                   │
                            Media Requests
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │        CLUSTARR         │
                      │  • Global Availability  │
                      │  • Smart Load Balancer  │
                      │  • Series Affinity      │
                      └────────────┬────────────┘
                                   │
            ┌──────────────────────┼──────────────────────┐
            │ (Tailscale / VPN / Reverse Proxy)           │
            ▼                      ▼                      ▼
┌───────────────────────┐ ┌───────────────────────┐ ┌───────────────────────┐
│     Node 1 (10TB)     │ │     Node 2 (10TB)     │ │     Node 3 (10TB)     │
│   Sonarr  │  Radarr   │ │   Sonarr  │  Radarr   │ │   Sonarr  │  Radarr   │
│   Plex / Jellyfin     │ │   Plex / Jellyfin     │ │   Plex / Jellyfin     │
└───────────────────────┘ └───────────────────────┘ └───────────────────────┘
```

---

## The Problem

Self-hosters frequently share Plex or Jellyfin libraries with friends who also run their own media servers. However, existing request managers are built around a single-server model:
* Wasted Storage: Multiple friends accidentally download identical movies and series across separate servers.
* Manual Checking: Users must manually search every friend's server before requesting a title to prevent duplicates.
* Uneven Capacity: One friend's storage pool hits 100% capacity while others still have terabytes of free space available.
* Storage Prices: Keep users from constantly buying more storage capacity.

---

## Planned Features

* Cluster-Wide Availability Aggregation: Syncs across all linked Plex, Jellyfin, Sonarr, and Radarr instances. If a movie or episode exists on *any* node, Clustarr marks it as **Available** across the entire cluster and displays which node hosts it.
* Intelligent Request Routing: Distributes incoming requests automatically using configurable strategies:
  * Round-Robin: Cycles evenly through all active nodes in sequence.
  * Free-Space Aware: Polls `/api/v3/diskspace` across connected nodes and routes new downloads to the server with the most free storage or lowest percentage used.
* Series Affinity: Detects if a node already hosts earlier seasons of a TV show and automatically routes new season/episode requests to that same server—preventing a single series from splitting across multiple friends' libraries.
* Node Health & Failover: Monitors node reachability and automatically pauses routing to offline servers until they come back online.
* Node Owner Controls: Lets individual server owners define minimum free-space cutoffs (e.g., pause requests under 500 GB), map preferred quality profiles, or toggle maintenance mode.

---

##  Roadmap

- [ ] **Phase 1: Foundation & Multi-Node Sync**
  - [ ] Fork upstream Seerr and establish local Docker development workflow
  - [ ] Extend configuration schema to link Sonarr, Radarr, Plex, and Jellyfin instances to cluster nodes
  - [ ] Aggregate library availability across all connected servers
- [ ] **Phase 2: Routing Engine & Affinity**
  - [ ] Implement Round-Robin request dispatcher
  - [ ] Add Series Affinity routing for multi-season TV shows
  - [ ] Implement node heartbeat checks and offline failover
- [ ] **Phase 3: Storage Balancing & Cluster UI**
  - [ ] Add Free-Space Aware routing via Sonarr/Radarr disk space APIs
  - [ ] Build cluster dashboard showing per-node storage metrics and title host badges
- [ ] **Phase 4: Documentation & v1.0 Release**
  - [ ] Publish Tailscale / WireGuard / Reverse Proxy networking guides
  - [ ] Release official Docker image

---

##  Looking for Contributors & Maintainers

Clustarr is currently a concept and architectural proposal seeking developers to bring it to life. 

* Developers: If you have experience with TypeScript, Next.js, Node.js, or the *arr API ecosystem and want to take the lead on building this fork—or even adopt the idea into an existing project—please jump into the Discussions tab!
* Self-Hosters: Have thoughts on routing logic, quality profiles, or edge cases? Share your feedback in **Discussions** so any developer who picks this up has a rock-solid blueprint to work from.


---

## License

Clustarr is open-source software licensed under the **MIT License**. Built upon the work of the [Seerr](https://github.com/seerr-team/seerr) team.
