# Bora Pular — página da política de privacidade

Fonte única das regras e do contexto deste repositório, para qualquer IA.

## Objetivo

Publicar no GitHub Pages a política de privacidade do app Bora Pular (exigida pela Play Store e pelo Health Connect). O repositório do app é privado; por isso esta página fica num repositório público separado (decisão do usuário, 30/11/2026).

## Releases (downloads)

As **Releases públicas** do app ficam aqui (o repositório do código é privado, então as releases de lá não abrem para o público), como o `painel_edge-releases` do Painel Edge. A cada versão: tag `vX.Y.Z` e `gh release create vX.Y.Z bora-pular.apk -R tazzeus/bora-pular` com as mesmas notas da release do repositório do app. **A release tem só um arquivo, sempre com o nome fixo `bora-pular.apk`** (pedido do usuário, 30/11/2026): a página do portfólio (`tazzeus.github.io/tazzeus/bora-pular.html`) e o perfil baixam direto de `releases/latest/download/bora-pular.apk`, link que não muda entre versões.

## Como atualizar

O texto **não** é editado aqui. A fonte única é `app/src/main/assets/privacidade/<idioma>.md` no repositório do app; lá, `python tools/gerar-pagina-privacidade.py <pasta-deste-repositorio>` gera `index.html` (português) e `en/index.html` (inglês). Depois, commit e push no `dev` deste repositório.

O GitHub Pages publica a partir do branch `dev`, na raiz. `.nojekyll` desliga o Jekyll.

## Regras gerais

- Idioma: português do Brasil em conversas, commits e textos.
- Git: branches `dev` e `main`; o `dev` é o padrão e recebe todos os commits e pushes. Nunca fazer push, merge ou PR para o `main` sem ordem explícita do usuário naquele momento.
- Na raiz, só o necessário. Segredos nunca são mostrados nem comitados (aqui não há nenhum).
