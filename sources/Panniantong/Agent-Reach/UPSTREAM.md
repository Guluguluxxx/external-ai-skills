# Agent Reach reviewed baseline

Pinned upstream: [14c213405669414492bda0f8d52cc6531d062c45](https://github.com/Panniantong/Agent-Reach/tree/14c213405669414492bda0f8d52cc6531d062c45), declared version 1.6.0, MIT. Pointer mode; no upstream copy is republished here.

The original Skill already prefers built-in public search and restricts Reach queries to reading. Retain it unchanged for occasional evaluation; do not globally register it or add it to automatic multi-device deployment yet. No personal adaptation was warranted during this evaluation.

Selected Windows live evidence (2026-10-26): Bilibili native search/video metadata worked; subtitle retrieval required login and stopped. One of three Bilibili search rows had neither BV id nor URL. GitHub repository/README read worked through the REST fallback; anonymous search was rate limited and the subsequent issue attempt was rejected by the shared cooldown. Web search and Exa extraction worked, including a Jina-failure fallback. V2EX node/topic APIs timed out; public web search and extraction returned a topic with 13 numbered replies. These are bounded observations, not uptime or completeness guarantees.

Source limits: GitHub reads at most 50 issue comments and 50,000 README characters; V2EX requests reply page 1 only. Search excerpts and video metadata do not establish full article/video contents. Login-channel capability was reviewed statically, not demonstrated.

Installation/security boundary: full setup installs defaults and links the Skill to detected agents. Browser paths may reuse connected site cookies; Bilibili subtitle handling explicitly attempts session reuse. The Bilibili dependency also provides browser-cookie extraction and write commands beyond Reach's read-only command surface. Windows private-file helpers do not establish restrictive NTFS ACLs. Optional setup may download runtimes and execute the uv installer. No such browser/setup paths were exercised.

Recommended maintenance: review upstream changes before any update; retain exact source/dependency versions and hashes; rebuild dependencies per machine. Keep public built-in search and the existing GitHub connector first. Automatic synchronization remains a separate user decision.
