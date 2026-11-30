# Claude no Marketing (pt-BR)

![Capa do guia](guia/capa.png)

Guia e skills para usar o Claude em marketing e mídia paga, em português. Feito pela [Ignit Agency](https://www.instagram.com/ignit.agency/).

## O que tem aqui

| Pasta | Conteúdo |
|---|---|
| [`guia/`](guia/) | O guia em PDF: 15 páginas, 12 capítulos, 48 prompts |
| [`prompts/`](prompts/) | Os mesmos 48 prompts em texto, prontos para copiar |
| [`skills/`](skills/) | 3 skills para o Claude: creators e UGC, TikTok Ads, lançamento/oferta/recompra |
| [`creditos/`](creditos/) | Licenças dos projetos que serviram de base para as skills |

## Os 12 capítulos

1. [Setup](prompts/01-setup.md): o Claude no seu time
2. [Pesquisa](prompts/02-pesquisa.md): mercado e cliente
3. [Posicionamento](prompts/03-posicionamento.md): o que você fala
4. [Planejamento](prompts/04-planejamento.md): trimestre e verba
5. [Conteúdo](prompts/05-conteudo.md): pauta que sai
6. [Vídeo](prompts/06-video.md): vídeo curto e UGC
7. [Creators](prompts/07-creators.md): creators e influencers
8. [Anúncios](prompts/08-anuncios.md): criativo e teste
9. [E-mail](prompts/09-e-mail.md): e-mail e recompra
10. [Lançamentos](prompts/10-lancamentos.md): lançamento na rua
11. [Relatórios](prompts/11-relatorios.md): número que decide
12. [Time](prompts/12-time.md): time rodando com IA

## Como usar os prompts

1. Comece pelo **P1.1**: cole o contexto da sua marca uma vez e peça para o Claude usar em toda a conversa.
2. Troque tudo que está entre **[colchetes]** pelos dados reais do seu negócio. Prompt sem dado real devolve resposta genérica.
3. Revise antes de publicar. Preço, número e promessa você confere na fonte.

## Como instalar as skills

Cada pasta em `skills/` tem um `SKILL.md`.

- **Claude Code:** copie a pasta da skill para `~/.claude/skills/` (ou para `.claude/skills/` dentro do seu projeto).
  ```bash
  git clone https://github.com/cristianocosta501-ai/claude-marketing-ptbr.git
  cp -r claude-marketing-ptbr/skills/* ~/.claude/skills/
  ```
- **claude.ai:** compacte a pasta da skill em .zip e envie na área de skills das configurações.

| Skill | Use quando |
|---|---|
| [`creators-ugc`](skills/creators-ugc/SKILL.md) | For montar programa de creators, influenciadores ou UGC, com identificação de publicidade pelo CONAR |
| [`tiktok-ads`](skills/tiktok-ads/SKILL.md) | For planejar, montar ou auditar campanhas de TikTok Ads |
| [`lancamento-oferta-recompra`](skills/lancamento-oferta-recompra/SKILL.md) | For planejar lançamento, oferta, recompra ou o ritmo semanal de marketing |

## Licença e créditos

- **Skills** (`skills/`): licença MIT. Elas foram adaptadas e reescritas em português a partir de projetos MIT: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), [thatrebeccarae/claude-marketing](https://github.com/thatrebeccarae/claude-marketing) e [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills). As licenças originais estão em [`creditos/`](creditos/).
- **Guia e prompts** (`guia/` e `prompts/`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt_BR). Pode usar, adaptar e compartilhar, inclusive comercialmente, citando a Ignit Agency.

Claude é marca da Anthropic. Este projeto é independente e não tem vínculo com a Anthropic.
