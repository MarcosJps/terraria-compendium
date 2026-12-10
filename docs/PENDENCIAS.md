# Pendências — recuperação v0.6.1

Auditoria inicial: 10/12/2026. Base: commit [feb3ab7](https://github.com/MarcosJps/terraria-compendium/commit/feb3ab7217358fd32a7c116e72cf2f7d3c084e0d). Este documento é reconstruído; não é uma cópia do relatório original.

## Linha de base medida

Dados extraídos por análise JSON da constante `guide` na prévia HTML do GitHub, sem alterar os registros:

| Indicador | Total |
|---|---:|
| Chefes | 18 |
| Combinações chefe/classe | 72 |
| Grupos | 17 |
| Fichas | 286 |
| Fichas marcadas verificadas na versão anterior | 4 |
| Fichas pendentes | 282 |
| Fichas com orientação | 246 |
| Nomes em inglês sem tradução | 242 |
| Receitas registradas | 4 |

Os estados anteriores foram preservados, não revalidados. Referência declarada: Terraria Vanilla 1.4.5.8 (Desktop) / guia moderno; demais itens pendentes de validação.

## P0 — recuperar estrutura e testes

- [x] Identificar arquivos inacessíveis na branch principal.
- [x] Confirmar que a prévia contém o catálogo.
- [x] Abrir branch isolada e [issue #2](https://github.com/MarcosJps/terraria-compendium/issues/2).
- [x] Reconstruir lista de traduções a partir do catálogo.
- [ ] Recuperar ZIP original ou reconstruir módulos, gerador, servidor e build com proveniência.
- [ ] Recuperar testes e rodar `npm test`, `npm run build:preview`.
- [ ] Revisar progressão por chefe/classe, incluindo requisitos de dificuldade e bioma.
- [ ] Reconstituir matriz editorial de progressão; nunca declarar auditoria completa sem fontes.

## P1 — qualidade do catálogo e interface

- [ ] Conferir individualmente as 282 fichas restantes, com fonte específica, data e versão.
- [ ] Traduzir os 242 nomes pendentes após consultar nomenclatura em português.
- [ ] Auditar URLs e licenciamento de sprites; manter fallback.
- [ ] Realizar QA em navegador real (390 px e desktop), teclado, hash e modo offline.

## Limitações

`src/app.js`, `src/styles.css`, `src/data/boss-guide.js`, `scripts/generate-boss-guide.py`, `docs/VALIDACAO.md` e `docs/AUDITORIA_PROGRESSAO.md` retornaram 404. O ZIP modular original não foi localizado. Os 13 testes são reportados no README anterior; não foram executados nesta auditoria. Nenhuma validação editorial ou de rede foi feita. Não alterar a versão publicada nem incluir login/backend.
