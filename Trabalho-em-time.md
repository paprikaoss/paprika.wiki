[🇺🇸 English](Team-sync) | 🇧🇷 Português

# Trabalho em time

`paprika serve --team` conecta o Paprika de cada pessoa, e os agentes delas, **ponto a ponto**: sem servidor central. O transporte é o [Iroh](https://iroh.computer), o documento se funde com um CRDT [Loro](https://loro.dev) e só as chaves do time são aceitas ([ADR 0004](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/adr/0004-sincronizacao-p2p-de-time.md)).

- Convite por link ou QR; convites expiram.
- Membros podem ser removidos e chaves trocadas; quem não é o fundador pode sair.
- Toda operação é assinada; a lista de chaves decide quem faz parte do time.

Limites hoje (v1): um time por instância, sem papéis de aprovação, desfazer reverte só transações locais.

Com Docker, `compose.team.yaml` liga o modo time (`PAPRIKA_TEAM_NAME` é o seu nome no time).

## Leia mais

- [Sincronização do time: como rodar, protocolos, arquivo do time e convites, limites](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/sincronizacao-time.md)
