# SPEC-022 — Approved prototype

The owner approved this prototype on **2026-10-09** ([SPEC-022](SPEC-022-Interface-Design-Navigation) DL-022-13). Every later M10 pull request is measured against it (DL-022-01).

- **Brand:** navy on near-neutral graphite surfaces (DL-022-05). The token values, with their measured contrast and colour-vision separation, are in [SPEC-022 › Approved tokens](SPEC-022-Interface-Design-Navigation#approved-tokens).
- **Source:** the interactive prototype is a claude.ai artifact, private to the owner: https://claude.ai/artifact/P2aaV4bdgs48CUKSYFzxC6. These images are rendered from the same source at 1440 px wide, so the target stays readable without access to it.
- **Data:** every figure, name and asset holding is fictitious.
- **States:** pages show their default state. Hover, focus, open menus, errors and masked values are shown per component on the component sheets.
- **Process record:** [#202](https://github.com/rafaelfqueiroz/allmywallet/issues/202).

## Palette

Tokens in both themes, the measured contrast table, and the colour-vision simulation of the brand against gain, loss and in-progress.

![Palette in light and dark themes](images/spec-022/01-paleta.png)

## Components

Every component in every state: button, field with instructions, select, file upload, route tabs, active navigation versus focus, cards, masked amounts, scope selector, account menu, status badges and the table with sorting and pagination.

### Light

![Component sheet, light theme](images/spec-022/02-componentes-claro.png)

### Dark

![Component sheet, dark theme](images/spec-022/03-componentes-escuro.png)

## Frame and account menu

The five-destination sidebar and the top bar with the masking toggle, with the account menu open.

### Light

![Frame with the account menu open, light theme](images/spec-022/04-moldura-claro.png)

### Dark

![Frame with the account menu open, dark theme](images/spec-022/05-moldura-escuro.png)

## Painel

### Light

![Painel, light theme](images/spec-022/06-painel-claro.png)

### Dark

![Painel, dark theme](images/spec-022/07-painel-escuro.png)

## Portfólio › Patrimônio

### Light

![Portfólio › Patrimônio, light theme](images/spec-022/08-patrimonio-claro.png)

### Dark

![Portfólio › Patrimônio, dark theme](images/spec-022/09-patrimonio-escuro.png)

## Configurações › Carteiras

### Light

![Configurações › Carteiras, light theme](images/spec-022/10-carteiras-claro.png)

### Dark

![Configurações › Carteiras, dark theme](images/spec-022/11-carteiras-escuro.png)

## Ajustes de 12/10/2026

After [#203](https://github.com/rafaelfqueiroz/allmywallet/issues/203)–[#214](https://github.com/rafaelfqueiroz/allmywallet/issues/214) landed, the owner reviewed the interface and reported thirteen gaps. These frames settle each of them and were approved on **2026-10-12** ([SPEC-022](SPEC-022-Interface-Design-Navigation) DL-022-24). The adjustment issues under [#201](https://github.com/rafaelfqueiroz/allmywallet/issues/201) are measured against them.

- **Source:** https://claude.ai/artifact/PxC7sxodnp7rrsRQwhBcLT, private to the owner. Every image below is rendered from that source at 1440 px.
- **Data:** fictitious.
- **Themes:** the light frames were approved. The dark ones are the same source rendered with the approved dark tokens.
- **Rules:** BR-022-16, 18, 32 and 36–40. Popups and menus are drawn open where the frame demonstrates them.

### Dashboard

Renamed from Painel. Every block sits in a panel, with corners of 8 px. The figure labelled "Valor aplicado" is the cost of current holdings, and its info icon explains it.

![Dashboard, light theme](images/spec-022/12-ajustes-dashboard-claro.png)

![Dashboard, dark theme](images/spec-022/13-ajustes-dashboard-escuro.png)

### Transações

- 8 columns instead of 11, and no horizontal scrolling.
- The broker sits under the asset, and status and origin share one cell.
- Row actions live in a "⋯" menu.
- Columns have fixed widths. Text that does not fit ends in an ellipsis, and the full text opens on hover, focus or tap.
- Bulk actions sit on a bar above the table.
- "Custo estimado" sits under the price it qualifies.

![Transações, light theme](images/spec-022/14-ajustes-transacoes-claro.png)

![Transações, dark theme](images/spec-022/15-ajustes-transacoes-escuro.png)

### Standard form — Editar carteira

- The form sits in a panel, with fields in 2 columns and labels above them.
- Instructions sit behind an info icon, shown open here on Tolerância.
- The delete button is at the bottom left. Cancelar and Salvar are at the bottom right.
- Below the form, a paginated table lists the assigned assets.

![Editar carteira, light theme](images/spec-022/16-ajustes-formulario-claro.png)

![Editar carteira, dark theme](images/spec-022/17-ajustes-formulario-escuro.png)

### Configurações › Carteiras › Minhas carteiras

Sections are main tabs; each section's tasks are pill tabs, with the primary action on the same row.

![Configurações › Carteiras, light theme](images/spec-022/18-ajustes-config-carteiras-claro.png)

![Configurações › Carteiras, dark theme](images/spec-022/19-ajustes-config-carteiras-escuro.png)

### Configurações › Importar › Enviar

The upload sits beside the B3 export guide.

![Importar › Enviar, light theme](images/spec-022/20-ajustes-config-importar-enviar-claro.png)

![Importar › Enviar, dark theme](images/spec-022/21-ajustes-config-importar-enviar-escuro.png)

### Configurações › Importar › Histórico

A paginated table with semantic status badges. The "⋯" menu of a failed import offers Descartar ([#200](https://github.com/rafaelfqueiroz/allmywallet/issues/200)).

![Importar › Histórico, light theme](images/spec-022/22-ajustes-config-importar-historico-claro.png)

![Importar › Histórico, dark theme](images/spec-022/23-ajustes-config-importar-historico-escuro.png)

### Configurações › Observar preços › Regras

![Observar preços, light theme](images/spec-022/24-ajustes-config-observar-claro.png)

![Observar preços, dark theme](images/spec-022/25-ajustes-config-observar-escuro.png)

### Standard — tables and panels

- The anatomy of a panel.
- Text aligns left and numbers right.
- Columns keep the same width when values are hidden.
- Long text is truncated.
- Which tables paginate and which do not.

![Tables and panels, light theme](images/spec-022/26-ajustes-padrao-tabelas-claro.png)

![Tables and panels, dark theme](images/spec-022/27-ajustes-padrao-tabelas-escuro.png)

### Standard — charts and labels

- Axes in abbreviated reais, and tooltips with the exact amount.
- The masked state of a chart.
- "Valor estimado" and "Custo estimado", each with its explanation.
- "Valor aplicado" and "Aportes líquidos", each with its explanation.

![Charts and labels, light theme](images/spec-022/28-ajustes-padrao-graficos-claro.png)

![Charts and labels, dark theme](images/spec-022/29-ajustes-padrao-graficos-escuro.png)
