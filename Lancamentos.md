[🇺🇸 English](Releases) | 🇧🇷 Português

# Lançamentos

O Paprika é lançado **à mão**: nada cria tag ou publica sozinho, e um release só sai quando o mantenedor diz, para aquela versão.

- As versões seguem [Versionamento Semântico](https://semver.org/lang/pt-BR/); a tag é `v<versão>`. `paprika --version` e a resposta `initialize` do MCP informam a versão.
- O [`CHANGELOG`](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CHANGELOG.md) tem uma seção **Unreleased**; o PR de release a transforma na seção da versão e atualiza todos os `package.json`.
- Antes do corte: `pnpm check` completo, paridade na GPU real, orçamentos de desempenho e um build da imagem que informe a versão certa.
- Enviar a tag roda o `release-image.yml`, que publica a imagem no GHCR (`ghcr.io/leonardo-moraes360/paprika`) com SBOM e assinatura cosign sem chave.

Baixe uma versão na [página de Releases](https://github.com/leonardo-moraes360/paprika/releases). O Paprika pode avisar quando houver versão nova, por opção e desligado por padrão ([guia de instalação](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/instalar.md)).

## Leia mais

- [Lançamentos: a lista completa](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/lancamento.md)
- [Docker: imagens publicadas e como conferir](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/docker.md)
- [Changelog](https://github.com/leonardo-moraes360/paprika/blob/main/docs/pt-BR/CHANGELOG.md)
