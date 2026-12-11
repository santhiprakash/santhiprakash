<picture>
  <source media="(min-width: 768px)" srcset="./assets/panel-nameplate.svg" />
  <img src="./assets/panel-nameplate-m.svg" alt="Santhi Prakash — Microsoft Certified Trainer. I run it, I fix it, I share what I learn. Live counts: fixes landed upstream, projects, merge rate, merges in the last 30 days." width="100%" />
</picture>

I run Azure operations for client tenants, land fixes in open-source projects people actually run, and share what I learn on the channel — build-first.

[santhiprakash.com](https://santhiprakash.com) · [LinkedIn](https://linkedin.com/in/santhiprakashb) · [YouTube](https://www.youtube.com/@santhiprakashb) · [connect@santhiprakash.com](mailto:connect@santhiprakash.com)

## 288 fixes landed upstream

Merged into other people's projects; these counts last changed 11 Dec 2026.
GitHub attributes 337 non-merge commits on those projects' default branches.

<picture>
  <source media="(min-width: 768px)" srcset="./assets/panel-lanes.svg" />
  <img src="./assets/panel-lanes-m.svg" alt="Six-month traces: platform work items for Azure, Microsoft 365 and AWS, and upstream merges per programming language." width="100%" />
</picture>

<picture>
  <source media="(min-width: 768px)" srcset="./assets/panel-agents.svg" />
  <img src="./assets/panel-agents-m.svg" alt="Coding agents operated: Claude Code, Codex CLI, Cursor, pi, Devin and Grok CLI, with what GitHub can attribute and how many upstream merges state AI assistance." width="100%" />
</picture>

<!-- upstream-projects:start -->
### Per project, refreshed daily

Counts come from first-party GitHub pull-request objects and commit history. `Commits` counts non-merge authored commits currently reachable on the default branch; contributor-graph totals can be stale after history rewrites.

| Project | Contribution areas | Merged | Submitted | Commits |
|:--|:--|:--:|:--:|:--:|
| [**Synara**](https://github.com/Emanuele-web04/synara) | Coding-agent workspace — server behavior and the web UI | ![16 merged](https://img.shields.io/badge/merged-16-C2974A) | ![20 submitted](https://img.shields.io/badge/submitted-20-14213D) | ![16 commits](https://img.shields.io/badge/commits-16-35618E) |
| [**Reactive Resume**](https://github.com/reactive-resume/reactive-resume) | Privacy-first resume builder — forms, schema, a11y | ![31 merged](https://img.shields.io/badge/merged-31-C2974A) | ![39 submitted](https://img.shields.io/badge/submitted-39-14213D) | ![30 commits](https://img.shields.io/badge/commits-30-35618E) |
| [**OpenMausBot**](https://github.com/milind-soni/OpenMausBot) | Agentic desktop bot — Electron, Windows/macOS edge cases | ![42 merged](https://img.shields.io/badge/merged-42-C2974A) | ![51 submitted](https://img.shields.io/badge/submitted-51-14213D) | ![55 commits](https://img.shields.io/badge/commits-55-35618E) |
| [**Remotion**](https://github.com/remotion-dev/remotion) | Programmatic video with React | ![26 merged](https://img.shields.io/badge/merged-26-C2974A) | ![51 submitted](https://img.shields.io/badge/submitted-51-14213D) | ![26 commits](https://img.shields.io/badge/commits-26-35618E) |
| [**HyperFrames**](https://github.com/heygen-com/hyperframes) | HTML-to-video tooling for agents | ![12 merged](https://img.shields.io/badge/merged-12-C2974A) | ![21 submitted](https://img.shields.io/badge/submitted-21-14213D) | ![12 commits](https://img.shields.io/badge/commits-12-35618E) |
| [**OpenShip**](https://github.com/oblien/openship) | Self-hosted deployment platform | ![20 merged](https://img.shields.io/badge/merged-20-C2974A) | ![37 submitted](https://img.shields.io/badge/submitted-37-14213D) | ![23 commits](https://img.shields.io/badge/commits-23-35618E) |
| [**OpenAlgo**](https://github.com/marketcalls/openalgo) | Algorithmic trading platform — sandbox orders and docs | ![12 merged](https://img.shields.io/badge/merged-12-C2974A) | ![15 submitted](https://img.shields.io/badge/submitted-15-14213D) | ![12 commits](https://img.shields.io/badge/commits-12-35618E) |
| [**Beszel**](https://github.com/henrygd/beszel) | Lightweight server monitoring | ![11 merged](https://img.shields.io/badge/merged-11-C2974A) | ![17 submitted](https://img.shields.io/badge/submitted-17-14213D) | ![11 commits](https://img.shields.io/badge/commits-11-35618E) |
| [**Prettier**](https://github.com/prettier/prettier) | Opinionated code formatting | ![8 merged](https://img.shields.io/badge/merged-8-C2974A) | ![28 submitted](https://img.shields.io/badge/submitted-28-14213D) | ![8 commits](https://img.shields.io/badge/commits-8-35618E) |
<!-- upstream-projects:end -->

## Three recent examples

- [**Navidrome #6364**](https://github.com/navidrome/navidrome/pull/6364) — installing the RPM on an SELinux-enforcing distro no longer raises an AVC denial: the service home is created without copying `/etc/skel`. Merged 25 Nov 2026.
- [**Nim #26785**](https://github.com/nim-lang/Nim/pull/26785) — growing a seq or string under `--mm:refc` now runs with the GC disabled, so a finalizer can no longer overwrite the elements mid-growth. Merged 24 Nov 2026.
- [**Salt #70810**](https://github.com/saltstack/salt/pull/70810) — the TCP publish server keeps TLS subscribers that present no client certificate when the master is configured for server-only TLS. Merged 24 Nov 2026.

## Notes to share

<picture>
  <source media="(min-width: 768px)" srcset="./assets/panel-cards.svg" />
  <img src="./assets/panel-cards-m.svg" alt="Two notes to share: an Azure VM locked out of RDP by brute force, and Nim #26785 on seq growth under refc — what happened, why, what fixed it, and the takeaway." width="100%" />
</picture>

## On the channel

Build-first walkthroughs — [subscribe](https://www.youtube.com/@santhiprakashb).

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=CVsvubTJsb0">
        <img src="https://img.youtube.com/vi/CVsvubTJsb0/hqdefault.jpg" alt="ZCode beginner guide" />
      </a><br/>
      <a href="https://www.youtube.com/watch?v=CVsvubTJsb0">ZCode: install, one safe change, verify</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=y8yeQb8wTa8">
        <img src="https://img.youtube.com/vi/y8yeQb8wTa8/hqdefault.jpg" alt="Granular terminal tutorial" />
      </a><br/>
      <a href="https://www.youtube.com/watch?v=y8yeQb8wTa8">Granular: the terminal for everybody</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://www.youtube.com/watch?v=JJ3DNTszo4o">
        <img src="https://img.youtube.com/vi/JJ3DNTszo4o/hqdefault.jpg" alt="Cline walkthrough" />
      </a><br/>
      <a href="https://www.youtube.com/watch?v=JJ3DNTszo4o">Cline: free AI coding agent, full walkthrough</a>
    </td>
  </tr>
</table>

---

The pinned repositories are products I maintain. The table above highlights my work across open-source projects. [**santhiprakash.com**](https://santhiprakash.com) · [**connect@santhiprakash.com**](mailto:connect@santhiprakash.com)
