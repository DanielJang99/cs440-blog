---
layout: post
title: "Inferring CDN Replica Selection from Latency Fingerprints"
date: 2026-11-30
paper_authors: "R. Kumar, F. E. Bustamante, M. Flores"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p023-Kumar.pdf"
week: 10
tags: [CDN, replica selection, DNS, consolidation]
---

## Key Idea
Most CDNs steer users based on their DNS resolver, so as resolvers consolidate to a few large operators (e.g., 8.8.8.8 and 1.1.1.1), they gain influence over where traffic is served from. This paper shows that the steering mechanism can be inferred from the outside by resolving the same content through resolvers at increasing distances, which produces a distinct latency fingerprint for DNS-based steering, global anycast, and regional anycast. Applying this heuristic to 17 CDNs across 19 countries, they find that anycast serves more individual objects, but DNS-based steering delivers the most bytes, which the authors attribute to heavy content like video favoring DNS's finer-grained control. Because DNS steering carries most of the traffic, replica selection becomes a question of resilience and control, not just performance.

## Critique
I found the paper's validation convincing, as it showed that their latency-based method cleanly recovers the documented strategies of Akamai, Cloudflare, and Edgio, and splitting Google's resources into two groups shows it can also infer hybrid deployments. 
Less convincing is how CRV values are mapped to different steering strategies: Fastly at 0.2–0.4 and NGENIX at ≈0.3 are called anycast, Google at 0.52–0.85 is called hybrid, and Edgio's CRV[1] of 0.2–0.3 counts as "low," but the paper never states where the boundaries are, so borderline CDNs seem classified by eye.
In addition, the paper repeatedly raises sovereignty and warns how traffic may be steered across borders, but never geolocates the assigned replicas to check how often content is actually served from outside the client's country.


## Connections
Like the [QUIC backscatter paper](/cs440-blog/2026/10/19/quic/) and [HiDe](/cs440-blog/2026/11/23/bgp/), this paper exposes hidden infrastructure decisions through a signal operators cannot control: latency, which HiDe also relies on because propagation delay can't be hidden the way BGP announcements can. 