---
name: tiktok-ads
description: Use ao planejar, montar, auditar ou otimizar campanhas de TikTok Ads: objetivo, estrutura, Spark Ads, criativo nativo, pixel e Events API, fadiga e checklist de auditoria.
---

# TikTok Ads

Base adaptada de `thatrebeccarae/claude-marketing` (skill tiktok-ads, licença MIT, Copyright (c) 2026 Rebecca Rae Barton), reescrita em português por Ignit Agency. Os benchmarks em dólar do original ficaram de fora de propósito: a referência é sempre o histórico da própria conta.

## Antes de mexer na conta
1. Entenda o negócio, a meta e o histórico da conta.
2. Comece com acesso somente leitura. Criar, ativar, pausar ou mudar verba só com aprovação de quem responde pela conta.
3. Confira no Gerenciador o nome atual de objetivos e formatos: o TikTok muda a interface com frequência.

## Objetivo certo
| Objetivo | Otimiza para | Quando |
|---|---|---|
| Alcance | impressões | lançamento, marca |
| Tráfego | clique no link | só quando não há evento de conversão confiável |
| Visualização de vídeo | 2 s ou 6 s | criar público de engajamento para remarketing |
| Interação com a comunidade | seguidores, visita ao perfil | crescer o perfil |
| Geração de leads | formulário instantâneo | B2C, serviço local |
| Conversões no site | compra, cadastro, carrinho | e-commerce e captura com pixel saudável |
| Vendas de produto (Shop) | compra no TikTok Shop | social commerce |

Regra: conversão só com evento disparando certo e volume suficiente para o aprendizado. Sem isso, comece com tráfego ou leads e suba o objetivo depois.

## Estrutura
- Poucas campanhas, de 1 a 3 grupos por campanha, de 3 a 5 criativos ativos por grupo.
- Teste as campanhas automatizadas do próprio TikTok contra a estrutura manual quando houver volume de conversão.
- Exclusões: compradores e clientes da base nos grupos de prospecção.
- Nomenclatura igual à das outras plataformas, para ler resultado por conceito de criativo.

## Formatos
- **In-Feed**: 9:16, som ligado, padrão de performance.
- **Spark Ads**: impulsiona post orgânico da marca ou de creator (pede código de autorização). Mantém curtidas e comentários: costuma ser o melhor formato para conteúdo de creator (ver a skill creators-ugc).
- **Catálogo e anúncio dinâmico**: remarketing de e-commerce.
- TopView e desafios de hashtag só com verba de marca e objetivo de alcance.

## Criativo nativo
Estrutura: gancho (0 a 3 s), valor ou história (3 a 15 s), chamada (últimos 3 s).
1. Gancho visual e falado no primeiro segundo; texto na tela desde o quadro 1.
2. Parecer TikTok, não anúncio: gravado no celular, pessoa real, fala direta.
3. Som ligado; trilha e voz fazem parte da mensagem.
4. Sempre 9:16, com a área segura livre (topo e base têm interface).
5. Cortes a cada 2 ou 3 segundos.
6. Creator e UGC tendem a superar peça de estúdio.
7. Música comercial só da biblioteca liberada para anúncios.

## Fadiga
O público do TikTok cansa mais rápido que o da Meta. Sinais: CTR caindo 3 dias seguidos, custo por resultado subindo com CPM estável, frequência semanal alta para o tamanho do público. Ação: manter uma fila de novos ganchos sobre corpo e chamada que já venceram e renovar criativo em ciclo curto.

## Mensuração
- Pixel base em todas as páginas e eventos padrão (ViewContent, AddToCart, InitiateCheckout, CompletePayment, Lead).
- Events API do lado do servidor junto com o pixel, deduplicado por event_id.
- Correspondência avançada (e-mail, telefone) com consentimento conforme a LGPD.
- UTM em todos os anúncios; concilie com o GA4 e com o caixa do negócio.
- Registre a janela de atribuição no relatório; não compare períodos com janelas diferentes.

## Checklist de auditoria
- [ ] Objetivo coerente com o evento disponível
- [ ] De 1 a 3 grupos por campanha, de 3 a 5 criativos por grupo
- [ ] Pixel e Events API disparando, sem duplicar
- [ ] Verba compatível com o volume de conversão para sair do aprendizado
- [ ] Criativo novo nos últimos 14 dias
- [ ] Sem sobreposição de público entre grupos; exclusões aplicadas
- [ ] Spark Ads em uso quando há conteúdo orgânico ou de creator vencedor
- [ ] Catálogo conectado (e-commerce)
- [ ] UTM e janela de atribuição documentadas

## Entrega
Relatório em português, para dono de negócio, com achado, evidência (print ou número da conta), impacto e próxima ação. Nunca inventar número; exemplo só com o rótulo "exemplo ilustrativo".
