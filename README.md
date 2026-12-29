# Skills de IA em português do Brasil

Catálogo de skills para agentes de IA, criadas por Junior Oliveira para tarefas do dia a dia no Brasil: revisar textos, montar anúncios de marketplace e documentar atendimentos de suporte Windows.

Este repositório é só uma vitrine. Cada skill é paga e vendida separadamente na SkillHQ. O download do pacote é feito pela página da SkillHQ depois da compra.

| Skill | Para que serve | Preço |
| --- | --- | --- |
| [humanizador-ptbr](https://skillhq.dev/skills/junior-oliveira/humanizador-ptbr) | Tirar vícios de IA de textos em português | $7 |
| [anuncios-ml-shopee](https://skillhq.dev/skills/junior-oliveira/anuncios-ml-shopee) | Criar e revisar anúncios para Mercado Livre, Shopee e TikTok Shop | $9 |
| [suporte-windows-chamados](https://skillhq.dev/skills/junior-oliveira/suporte-windows-chamados) | Orientar diagnósticos no Windows 10/11 e gerar relatórios de chamados | $7 |

Preços em dólares americanos. A compra é feita na SkillHQ; confira o valor atual na página de cada skill.

## humanizador-ptbr — $7

[Ver no SkillHQ →](https://skillhq.dev/skills/junior-oliveira/humanizador-ptbr)

Reescreve textos para soar como uma pessoa escrevendo em português do Brasil. Remove expressões repetitivas como "vale ressaltar", "no cenário atual" e "é fundamental destacar", além de excesso de travessões, traduções literais do inglês e listas engessadas. Preserva os fatos e a opinião de quem escreveu.

- Seis perfis: WhatsApp, LinkedIn, Instagram, e-mail comercial, blog e TCC.
- Três intensidades: leve, equilibrado e direto. Também dá para pedir só a auditoria, sem reescrever.
- Entrega o texto revisado, um resumo das mudanças e um índice de 0 a 100 que mede a presença de vícios de escrita. Esse índice não determina se um texto foi ou não escrito por IA.

**Indicado para:** social media, agências, equipes comerciais, redatores e estudantes.

## anuncios-ml-shopee — $9

[Ver no SkillHQ →](https://skillhq.dev/skills/junior-oliveira/anuncios-ml-shopee)

Monta anúncios a partir da ficha do produto, de anotações e de avaliações reais de clientes. Dados que não foram informados ficam marcados como tal, sem inventar medidas, compatibilidade ou depoimentos.

- Entrega 3 títulos por canal (Mercado Livre e/ou Shopee), descrição curta para leitura no celular, tabela de atributos, 5 respostas para perguntas frequentes e roteiro de vídeo de 30 segundos para TikTok Shop ou Reels.
- Inclui um validador que aponta títulos acima do limite, excesso de maiúsculas, informações de contato e promessas que podem causar problemas na moderação.
- Aproveita dúvidas e reclamações das avaliações para melhorar a descrição.

**Indicado para:** vendedores, operadores de marketplace e agências de e-commerce.

## suporte-windows-chamados — $7

[Ver no SkillHQ →](https://skillhq.dev/skills/junior-oliveira/suporte-windows-chamados)

Orienta o diagnóstico de problemas no Windows 10 e 11 e transforma listas de chamados em relatórios.

- Guias para lentidão, disco em 100%, fila de impressão travada, rede/Wi-Fi/DNS, Windows Update e falta de espaço em disco.
- Começa com comandos de consulta em PowerShell ou CMD e pede autorização antes de ações que alteram o sistema, como limpar a fila de impressão ou redefinir a rede.
- Gera relatórios a partir de CSV ou JSON, separados por sistema operacional e divididos em Resolvidos e Não resolvidos. Também escreve a mensagem de encerramento de um atendimento e uma versão curta para WhatsApp, cuidando para não expor nomes desnecessariamente.

**Indicado para:** técnicos de campo, prestadores de TI e help desk.

## Compatibilidade e uso

As skills seguem o padrão [Agent Skills](https://agentskills.io/specification) e podem ser usadas no Cursor e no Claude. Cada pacote inclui exemplos e um script em Python 3.9 ou superior, que usa apenas a biblioteca padrão e grava texto em UTF-8 no Windows. Os agentes também conseguem seguir as instruções manualmente quando o Python não está disponível.

Depois de comprar, copie a pasta da skill para:

- Cursor: `.cursor/skills/<nome-da-skill>`
- Claude: `.claude/skills/<nome-da-skill>`

Então peça ao agente, por exemplo:

> Reescreva este e-mail comercial de forma mais natural, sem mudar as informações.

> Monte o anúncio deste produto para o Mercado Livre usando a ficha e as avaliações abaixo.

> Gere o relatório dos chamados deste CSV e uma versão resumida para o WhatsApp.

## Em breve (Lote 2)

Em planejamento, ainda sem data de lançamento:

- **pix-mei-financas**: organização de entradas e saídas via Pix e resumo financeiro para MEIs.
- **receita-saude-carne-leao**: organização de pagamentos de pacientes, recibos do Receita Saúde e preparação de dados para o Carnê-Leão.
- **seo-geo-br**: revisão de páginas em português do Brasil para buscadores e respostas geradas por IA (GEO).

## Direitos

As skills vendidas na SkillHQ são de uso proprietário. A compra permite usar a skill nos próprios agentes, sem autorização para redistribuir o pacote. As skills não têm vínculo com Mercado Livre, Shopee, TikTok, Microsoft ou as demais empresas citadas.

Sugestões de novas skills são bem-vindas na aba [Issues](https://github.com/jun10rdezope/skills-ia-ptbr/issues).
