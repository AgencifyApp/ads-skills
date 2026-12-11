# Skills do Agencify Ads

Skills de trabalho de Google Ads e Meta Ads que a sua IA executa nas suas contas reais: achar gasto que não trouxe resultado, auditar uma conta, acompanhar o ritmo da verba, revisar uma página de destino. Cada skill lê os dados pelo Agencify, mostra o que mudaria e espera o seu sim antes de mudar qualquer coisa.

[English](README.md) · [Español](README.es.md)

## O que você precisa

- Uma conta no Agencify com uma conta de Meta Ads ou Google Ads conectada. [Crie a sua conta e conecte a sua IA](https://www.agencifyapp.com/pt-BR/mcp?utm_source=github&utm_medium=skills&utm_content=readme). Dá para começar no teste grátis.
- Claude, Codex ou ChatGPT.

As skills são escritas em inglês. A sua IA responde no idioma em que você escreve.

## Como começar

Já conectou o Agencify ao seu assistente? Você já pode pedir com as suas palavras. Instalar as skills abaixo acrescenta o passo a passo do Agencify para cada trabalho.

### Claude Code

Rode estes dois comandos dentro do Claude Code:

    /plugin marketplace add AgencifyApp/ads-skills
    /plugin install agencify-ads@agencifyapp

O plugin traz as skills e a conexão com o Agencify. Rode `/mcp`, escolha `agencify` e entre com a sua conta do Agencify.

### Claude (web e desktop)

1. Conecte o Agencify: no Claude, adicione um conector personalizado com o endereço `https://www.agencifyapp.com/api/mcp` e entre com a sua conta do Agencify.
2. Adicione uma skill: baixe a pasta dela em `skills/`, compacte em ZIP e envie em Customize > Skills > Create skill > Upload a skill. As skills precisam da execução de código ligada.

### Codex

Rode no terminal:

    codex plugin marketplace add AgencifyApp/ads-skills
    codex plugin add agencify-ads@agencifyapp

O plugin traz as skills e a conexão com o Agencify. Rode `codex mcp login agencify` e entre com a sua conta do Agencify.

### ChatGPT

Conferimos este caminho numa conta Pro, no ChatGPT pelo navegador, em dezembro de 2026. Nos planos Free e Plus e no aplicativo de desktop, ainda não conferimos, e os nomes das opções podem mudar.

1. Conecte o Agencify: em Plugins, clique em Adicionar e escolha “Adicionar servidor MCP personalizado”. Dê um nome, cole `https://www.agencifyapp.com/api/mcp` em URL do servidor, escolha OAuth e marque a caixa de confirmação. Na tela de autorização do Agencify, escolha a empresa e o nível de acesso.
2. Instale a skill que você quer usar: em Plugins, abra a aba Habilidades, clique em Adicionar habilidade, escolha “Criar com o editor” e cole o texto do `SKILL.md` dela. A opção “Carregar do seu computador” também aparece, mas ainda não a testamos.
3. Peça com as suas palavras. O ChatGPT segue a skill instalada e lê os dados pelo Agencify.

## Skills

12 skills nesta versão.

| Skill | O que faz |
|---|---|
| `audit-google-ads` | Audita a conta do Google Ads de um cliente a partir do Raio-X do Agencify e de uma checagem ao vivo das conversões, por área e com o dinheiro em jogo, e aplica as correções escolhidas, uma por vez, depois da prévia e do seu sim. |
| `audit-meta-ads` | Audita a conta da Meta (Facebook e Instagram) de um cliente a partir do Raio-X do Agencify e de uma checagem ao vivo do pixel e dos eventos de cada campanha, por área e com o dinheiro em jogo, e aplica as correções escolhidas, uma por vez, depois da prévia e do seu sim. |
| `check-ad-to-page-match` | Confere, página por página, se a página de destino entrega o que os anúncios do Google e da Meta prometem, pelo que o Raio-X do Agencify leu em cada página, e, com o seu sim, cria uma nova versão do anúncio escrita para combinar com a página. |
| `check-creative-fatigue` | Mostra os anúncios da Meta que estão cansando, quanto cada um piorou contra as próprias melhores semanas e contra os outros anúncios, e, com o seu sim, pausa os que têm outros anúncios ativos para assumir. |
| `compare-devices` | Compara o custo por resultado no celular e no computador, no Google Ads e na Meta, contra a meta do cliente, e, quando o Agencify achou um dispositivo gastando à toa na Meta, exclui esse dispositivo com o seu sim. |
| `explain-quality-score` | Explica, palavra por palavra, por que o Índice de Qualidade está baixo no Google Ads, pelas três partes que o Google avalia (taxa de cliques esperada, relevância do anúncio e experiência na página), como lidas pelo Raio-X do Agencify, e, com o seu sim, cria um novo anúncio de pesquisa escrito para essas palavras. |
| `find-wasted-spend` | Acha o gasto sem resultado nas contas do Google Ads e da Meta de um cliente (termos de pesquisa, palavras-chave, anúncios) e, com o seu sim, adiciona as palavras negativas ou pausa os itens. |
| `mine-search-terms` | Mostra as buscas do Google Ads que já trouxeram resultado, mais ideias parecidas, que valem virar palavra-chave, e, com o seu sim, adiciona ao grupo de anúncios. |
| `review-landing-page` | Revisa as páginas de destino dos anúncios a partir das checagens do Raio-X do Agencify em cada página (título, oferta, chamada para ação, prova, confiança, formulário e contato no celular, velocidade medida no celular) e diz o que mudar na página. |
| `spot-anomalies` | Confere hoje as contas do Google Ads e da Meta de todos os clientes atrás de saltos de gasto ou de custo por resultado, quedas de resultado e impressões ou cliques fora do normal, pela vigia de contas do Agencify, sem mudar nenhuma campanha. |
| `summarize-the-week` | Resume a última semana de todos os clientes no Google Ads e na Meta, com gasto, resultados e custo contra a semana anterior e contra a meta de cada cliente, mais os cartões abertos do Raio-X com mais dinheiro em jogo, e, se você quiser e aprovar, agenda o relatório por cliente. |
| `track-budget-pacing` | Projeta onde o gasto do cliente no Google Ads e na Meta fecha o mês no ritmo de hoje, compara com o teto mensal que você informa, calcula a diária para chegar nele e, com o seu sim, muda a diária de cada campanha. |

Peça com as suas palavras, por exemplo "Onde estou gastando sem resultado na conta da Loja Aurora?". A IA escolhe a skill.

## O que uma skill pode mudar

- A skill mostra a lista do que mudaria, com o antes e o depois, e espera o seu sim no chat.
- Ela muda só os itens que você escolheu. Se um passo falha, ela diz quais itens mudaram e quais não.
- Toda mudança aparece no Histórico do Agencify.
- O Agencify lê e muda só as contas de anúncios que você conectou, com o acesso que você escolheu ao conectar: só leitura ou leitura e alteração.

## Privacidade e suporte

- Política de privacidade: [agencifyapp.com](https://www.agencifyapp.com/legal-privacy_policy?utm_source=github&utm_medium=skills&utm_content=readme)
- Ajuda com a conexão: [Como conectar sua IA ao Agencify](https://www.agencifyapp.com/pt-BR/help/articles/guia-tecnico-mcp-agencify?utm_source=github&utm_medium=skills&utm_content=readme)
- Problema com uma skill: [abra uma issue](https://github.com/AgencifyApp/ads-skills/issues)

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
