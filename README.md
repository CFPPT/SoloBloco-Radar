# SoloBloco Radar

Página simples, em português de Portugal e inglês, que explica o que é o
Bitcoin, como funciona a Mineração e o que são os mini miners, mostra a rede ao
vivo e regista os blocos encontrados por miners solo e os blocos Unknown
desde a criação do Bitaxe (16 de maio de 2022). Inclui ainda uma
calculadora de probabilidades para mineração solo (com exemplos a 0,5, 1
e 5 TH/s à dificuldade atual), uma aba discreta, «Mini Miners Ligados»,
com os workers ativos na Public Pool e na Solo CK (CKPool) segundo as
fontes oficiais de cada pool, e um «Guia de Mineração» em seis passos,
com exemplos de configuração das duas pools, glossário curto e
referências oficiais, do equipamento e do endereço Bitcoin próprio à
configuração, manutenção e expectativas realistas. O guia e a página são
apenas educativos e informativos: não são aconselhamento financeiro nem
recomendação de investimento ou de compra, não pretendem induzir ninguém a
gastar dinheiro, e minerar envolve custos e riscos e pode não gerar
qualquer retorno. As explicações incluem o conceito de hashrate e uma enumeração
informativa de equipamentos domésticos conhecidos, sem recomendação de
aquisição.

Apenas leitura de dados públicos: sem contas, sem chaves, sem servidor
próprio e sem serviços de terceiros. Os dados da rede provêm da API
pública da [mempool.space](https://mempool.space). Os dados das pools
provêm das fontes oficiais da [Public Pool](https://web.public-pool.io)
e da [Solo CK (CKPool)](https://solo.ckpool.org), lidas periodicamente
pelo automatismo deste repositório (ver abaixo) e guardadas em
`pools.json`, que a página lê do próprio site.

---

A simple page, in European Portuguese and English, explaining what Bitcoin
is, what mining is and what mini miners are, showing the live network and
recording solo-mined blocks and Unknown blocks since the creation of the
Bitaxe (16 May 2022). It also includes a probability calculator for solo
mining (with examples at 0.5, 1 and 5 TH/s at the current difficulty),
a discreet “Connected Mini Miners” tab with active workers on Public
Pool and Solo CK (CKPool) according to each pool's official source, and
a six-step “Mining Guide” with configuration examples for both pools, a
short glossary and official references, from the equipment and one's own
Bitcoin address to configuration, maintenance and realistic expectations.
The guide and the page are educational and informational only: they are
not financial advice or a recommendation to invest or to purchase
anything, they are not intended to induce anyone to spend money, and
mining involves costs and risks and may produce no return at all. The explanations include the concept
of hashrate and an informational list of well-known home devices, without
any recommendation to purchase.

Public data only, read-only: no accounts, no keys, no backend of its own
and no third-party services. Network data comes from the public
[mempool.space](https://mempool.space) API. Pool data comes from the
official [Public Pool](https://web.public-pool.io) and
[Solo CK (CKPool)](https://solo.ckpool.org) sources, read periodically
by this repository's automation (see below) and stored in `pools.json`,
which the page reads from its own site.

## Como executar localmente / Running locally

Não é necessário qualquer processo de compilação. Basta abrir o ficheiro
`index.html` no navegador, ou servir a pasta com um servidor estático
simples:

No build step is required. Open `index.html` in a browser, or serve the
folder with a simple static server:

```bash
python3 -m http.server 8000
# depois abrir http://localhost:8000
```

## Publicar no GitHub Pages / Publishing on GitHub Pages

1. Criar um repositório novo no GitHub (por exemplo, `solobloco-radar`).
2. Enviar o conteúdo desta pasta para o repositório.
3. No repositório, abrir **Settings → Pages** e escolher a branch principal
   (`main`) e a pasta raiz (`/`) como fonte.
4. A página fica disponível em
   `https://<utilizador>.github.io/solobloco-radar/`.

1. Create a new GitHub repository (for example, `solobloco-radar`).
2. Upload the contents of this folder to the repository.
3. In the repository, open **Settings → Pages** and select the main branch
   (`main`) and the root folder (`/`) as the source.
4. The page becomes available at
   `https://<username>.github.io/solobloco-radar/`.

## Fontes e metodologia / Sources and methodology

- Dados da rede (bloco atual, taxas, mempool, hashrate, dificuldade e
  próximo ajuste) e histórico de blocos: API pública da mempool.space.
- Workers ligados: fontes oficiais da Public Pool (workers ativos nos
  últimos cinco minutos e hashrate combinado) e da Solo CK/CKPool
  (utilizadores, workers e hashrate médio de uma hora), lidas pelo
  automatismo deste repositório para `pools.json`, com a hora da leitura
  indicada na página. As definições diferem entre pools e os números não
  se somam; a Solo CK inclui miners grandes e hashrate alugado. Refere-se
  apenas a estas duas pools e não representa o total mundial: dispositivos
  ligados a outras pools, a pools privadas ou diretamente a um nó próprio
  não estão incluídos.
- Consideram-se blocos solo os atribuídos às pools Solo CK, Public Pool,
  Braiins Solo e FutureBit Apollo Solo, nas quais quem encontra o bloco
  recebe a recompensa integral.
- **Unknown** significa que a pool não foi identificada. Pode tratar-se de
  um miner solo privado, de uma pool sem assinatura conhecida ou de
  hashrate alugado dirigido a uma configuração própria sem assinatura
  identificável. Não permite, por si só, concluir que se tratou de mineração solo e, por
  essa razão, estes blocos são apresentados separadamente.
- O histórico recua a 16 de maio de 2022, data de criação do
  [repositório original do Bitaxe](https://github.com/skot/bitaxe).
- O preço é apresentado apenas em euros, em formato discreto, a partir da
  mempool.space e, quando esta não responde, de uma fonte pública
  alternativa.
- A data estimada do halving assume uma média de cerca de 10 minutos por bloco.
- O conteúdo da página, incluindo o Guia de Mineração, é apenas educativo
  e informativo: não é aconselhamento financeiro nem recomendação de
  investimento ou de compra, e não pretende induzir ninguém a gastar
  dinheiro. Minerar envolve custos e riscos e pode não gerar qualquer
  retorno.
- Os valores mais recentes ficam guardados no navegador (localStorage)
  para apresentação imediata. Com a página aberta, os dados da rede
  atualizam automaticamente cerca de 30 em 30 segundos e os das pools
  são relidos cerca de minuto a minuto; o botão Atualizar força uma
  leitura imediata. Cada pedido tem um limite de tempo; se uma fonte
  falhar, mantêm-se os valores mais recentes com a hora da última
  leitura e tenta-se de novo no ciclo seguinte. O próximo ajuste de
  dificuldade é sempre recalculado a partir da altura atual, pelo que
  uma data estimada passada nunca é apresentada como futura.

- Network data (current block, fees, mempool, hashrate, difficulty and
  next adjustment) and block history: public mempool.space API.
- Connected workers: official Public Pool source (workers active in the
  last five minutes and combined hashrate) and Solo CK/CKPool source
  (users, workers and one-hour average hashrate), read by this
  repository's automation into `pools.json`, with the reading time shown
  on the page. Definitions differ between pools and the figures must not
  be added together; Solo CK includes large miners and rented hashrate.
  It refers to these two pools only and does not represent the worldwide
  total: devices connected to other pools, to private pools or directly
  to their own node are not included.
- Solo blocks are those attributed to the Solo CK, Public Pool, Braiins
  Solo and FutureBit Apollo Solo pools, in which whoever finds the block
  receives the full reward.
- **Unknown** means the pool was not identified. It may be a private solo
  miner, a pool without a known signature, or rented hashrate directed at
  a private setup without an identifiable signature. On its own, it does not establish that the block was solo
  mined, and these blocks are therefore shown separately.
- The history goes back to 16 May 2022, the creation date of the
  [original Bitaxe repository](https://github.com/skot/bitaxe).
- The price is shown in euros only, discreetly, from mempool.space and,
  when it does not respond, from an alternative public source.
- The estimated halving date assumes an average of approximately 10 minutes per block.
- The content of the page, including the Mining Guide, is educational and
  informational only: it is not financial advice or a recommendation to
  invest or to purchase anything, and it is not intended to induce anyone
  to spend money. Mining involves costs and risks and may produce no
  return at all.
- The most recent values are stored in the browser (localStorage) for
  immediate display. While the page is open, network data refreshes
  automatically about every 30 seconds and pool data is re-read about
  once a minute; the Refresh button forces an immediate reading. Each
  request has a timeout; if a source fails, the most recent values are
  kept with the time of the last reading and retried on the next cycle.
  The next difficulty adjustment is always recalculated from the current
  height, so a past estimated date is never shown as a future one.

## Automatismo dos dados das pools / Pool data automation

As fontes oficiais das duas pools não autorizam a leitura direta a partir
de outros sites, pelo que a página não as lê no navegador. Em vez disso,
o workflow `.github/workflows/update-pools.yml` (GitHub Actions, gratuito
neste repositório, sem segredos nem terceiros) lê as duas fontes oficiais,
valida os valores, mantém a última leitura boa de cada pool se uma falhar
e atualiza `pools.json` com a hora da leitura. O GitHub só permite
agendar de 5 em 5 minutos, no mínimo, e a execução pode atrasar alguns
minutos; a página relê `pools.json` a cada minuto, mostra sempre a hora
da leitura e avisa se os dados tiverem mais de 15 minutos. Como
`pools.json` é atualizado pelo automatismo, não é necessário voltar a
enviá-lo manualmente em atualizações futuras da página.

The two pools' official sources do not allow direct reading from other
websites, so the page does not read them in the browser. Instead, the
`.github/workflows/update-pools.yml` workflow (GitHub Actions, free in
this repository, with no secrets and no third parties) reads both
official sources, validates the values, keeps each pool's last good
reading if one fails, and updates `pools.json` with the reading time.
GitHub only allows scheduling every 5 minutes at most, and runs may be
delayed by a few minutes; the page re-reads `pools.json` every minute,
always shows the reading time, and warns if the data is more than
15 minutes old. As `pools.json` is updated by the automation, there is
no need to upload it manually again in future page updates.

## Privacidade / Privacy

A página não pede contas nem chaves e não recolhe dados pessoais. Apenas
lê dados públicos da rede Bitcoin e guarda, no navegador do visitante, a
língua escolhida e os valores mais recentes apresentados.

The page asks for no accounts and no keys and collects no personal data.
It only reads public Bitcoin network data and stores, in the visitor's
browser, the chosen language and the most recent values displayed.

## Estrutura / Structure

```
index.html                  página completa (HTML, CSS, JavaScript e moeda embutida)
pools.json                  dados das pools, atualizados pelo automatismo
.github/workflows/update-pools.yml   automatismo que atualiza pools.json
README.md
LICENSE.txt                 licença MIT
```

## Licença / License

MIT — ver [LICENSE.txt](LICENSE.txt). / MIT — see [LICENSE.txt](LICENSE.txt).
