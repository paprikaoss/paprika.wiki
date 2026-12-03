🇺🇸 English | [🇧🇷 Português](Trabalho-em-time)

# Team sync

`paprika serve --team` connects each person's Paprika, and their agents, **peer to peer**: no central server. Transport is [Iroh](https://iroh.computer), the document merges with a [Loro](https://loro.dev) CRDT, and only the team's keys are accepted ([ADR 0004](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/adr/0004-p2p-team-sync.md)).

- Invite by link or QR; invites expire.
- Members can be removed and keys rotated; a member who is not the founder can leave.
- Every operation is signed; the allowlist decides who is part of the team.

Limits today (v1): one team per instance, no approval roles, undo reverts local transactions only.

With Docker, `compose.team.yaml` turns team mode on (`PAPRIKA_TEAM_NAME` names you on the team).

## Read more

- [Team sync: running it, protocols, team file and invites, limits](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/team-sync.md)
