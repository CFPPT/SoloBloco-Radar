# SoloBloco Radar

Página simples, em português de Portugal e inglês, que explica o que é o
Bitcoin, o que é a Mineração e o que são os mini miners, mostra a rede ao
vivo e regista os blocos encontrados por miners solo e os blocos Unknown
desde a criação do Bitaxe (16 de maio de 2022). Inclui ainda uma
calculadora de probabilidades para mineração solo, uma aba discreta,
«Mini Miners Ligados», com a contagem ao vivo de mini miners ligados à
Public Pool, e um «Guia de Mineração» em sete secções, com glossário e
referências oficiais, do equipamento e do endereço Bitcoin próprio à
configuração, manutenção e expectativas realistas. O guia e a página são
apenas educativos e informativos: não são aconselhamento financeiro nem
recomendação de investimento ou de compra, não pretendem induzir ninguém a
gastar dinheiro, e minerar envolve custos e riscos e pode não gerar
qualquer retorno. As explicações incluem o conceito de hashrate e uma enumeração
informativa de equipamentos domésticos conhecidos, sem recomendação de
aquisição.

Apenas leitura de dados públicos: sem contas, sem chaves, sem servidor
próprio. Os dados provêm das APIs públicas da
[mempool.space](https://mempool.space) e da
[Public Pool](https://web.public-pool.io).

---

A simple page, in European Portuguese and English, explaining what Bitcoin
is, what mining is and what mini miners are, showing the live network and
recording solo-mined blocks and Unknown blocks since the creation of the
Bitaxe (16 May 2022). It also includes a probability calculator for solo
mining, a discreet “Connected Mini Miners” tab with the live count of
mini miners connected to Public Pool, and a seven-section “Mining Guide”
with a glossary and official references, from the equipment and one's own
Bitcoin address to configuration, maintenance and realistic expectations.
The guide and the page are educational and informational only: they are
not financial advice or a recommendation to invest or to purchase
anything, they are not intended to induce anyone to spend money, and
mining involves costs and risks and may produce no return at all. The explanations include the concept
of hashrate and an informational list of well-known home devices, without
any recommendation to purchase.

Public data only, read-only: no accounts, no keys, no backend of its own.
Data comes from the public [mempool.space](https://mempool.space) and
[Public Pool](https://web.public-pool.io) APIs.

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
- Contagem de mini miners ligados: ponto de acesso público da Public Pool,
  com o total de dispositivos e a repartição por equipamento reportado
  (Bitaxe, NerdQAxe++ e NerdMiner, incluindo ligações Stratum V2). Refere-se
  apenas à Public Pool e não representa o total mundial: dispositivos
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
  para apresentação imediata; a página atualiza em segundo plano ao abrir,
  quando os dados têm mais de dois minutos, e através do botão Atualizar.
  Cada pedido tem um limite de tempo, e a falha de uma secção não apaga
  os restantes dados.

- Network data (current block, fees, mempool, hashrate, difficulty and
  next adjustment) and block history: public mempool.space API.
- Connected mini miner count: public Public Pool endpoint, with the total
  number of devices and the breakdown by reported equipment (Bitaxe,
  NerdQAxe++ and NerdMiner, including Stratum V2 connections). It refers to
  Public Pool only and does not represent the worldwide total: devices
  connected to other pools, to private pools or directly to their own node
  are not included.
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
  immediate display; the page refreshes in the background on opening, when
  data is more than two minutes old, and through the Refresh button. Each
  request has a timeout, and the failure of one section does not erase the
  remaining data.

## Privacidade / Privacy

A página não pede contas nem chaves e não recolhe dados pessoais. Apenas
lê dados públicos da rede Bitcoin e guarda, no navegador do visitante, a
língua escolhida e os valores mais recentes apresentados.

The page asks for no accounts and no keys and collects no personal data.
It only reads public Bitcoin network data and stores, in the visitor's
browser, the chosen language and the most recent values displayed.

## Estrutura / Structure

```
index.html                  página completa e autónoma (HTML, CSS, JavaScript e moeda embutida)
README.md
LICENSE.txt                 licença MIT
```

## Licença / License

MIT — ver [LICENSE.txt](LICENSE.txt). / MIT — see [LICENSE.txt](LICENSE.txt).
