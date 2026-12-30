# Painel do plano de ação 2027

`index.html` é a cópia do código do painel publicado em https://claude.ai/artifact/Fa92a5G141Yy9JLfXBHMs7.
Editar aqui não muda o painel: é preciso publicar de novo no mesmo endereço.

Os dados não ficam neste arquivo. Coleções do banco do painel:

| Coleção | Conteúdo |
|---|---|
| `base/acoes` | Plano original, 184 ações. Só editores alteram |
| `acoes/<id>` | Ação alterada ou criada; vale sobre a base. `decisao` = mês da reunião em que nasceu |
| `base/verbas` | As 40 ações que precisam de verba, por grupo; `junto` = ação de realização coberta pela mesma verba |
| `aprovacoes/<id>` | Verba aprovada ou recusada. Só editores gravam. O pedido fica em `acoes/<id>.orc` |
| `responsaveis/<área>` | Nome e e-mail de quem responde |
| `pessoas/<usuário>` | Áreas que a pessoa escolheu em "Minhas ações" |
| `resultados/<id>` | Faturamento e indicadores: meta e realizado |
| `leituras/sankhya` | Última consulta ao ERP e a base de 2026 no mesmo critério |
| `envios/<área>` | Último e-mail de cobrança |

Conectores usados, com a conta de quem está no painel: Sankhya (`sankhya_query`, só leitura) e Microsoft 365 (`outlook_send_mail`).

Faturamento: `AD_VW_COM_VENDAS`, soma de `FATURAMENTO_ITEM` nos grupos `Linha%` e `Decor%`. Reproduz os 12 meses de 2026 do plano.
