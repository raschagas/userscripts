# userscripts

Userscripts pessoais para Violentmonkey ou Tampermonkey (Edge, Chrome, Firefox e Edge/Kiwi no
Android). Cada arquivo em `src/` é autocontido: sem `@require` ou biblioteca externa. Acessam a rede só: a continuação de buscas
AliExpress (própria origem), Música (web service do MusicBrainz), Notas integradas (o próprio News Reader), Impressão direta
(impressoras de rede cadastradas no aparelho e o PDF do próprio News Reader) e Zotero (os destinos do Zotero); os demais não acessam a rede. Padrão visual próprio: tokens `--us-*`, círculo 12/12 px, véu, painel/gaveta com sliders.

## Instalar

Com o gerenciador instalado, abra o link "raw" do script; ele oferece a instalação. As atualizações
chegam sozinhas: o gerenciador compara `@version` com o `@updateURL`.

| Script | O que faz | Instalar |
|---|---|---|
| Filtro de lojas | nota e vendas em cada anúncio; esmaece/oculta reprovados | [shop-filter.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/shop-filter.user.js) |
| MakerWorld | modelos/criadores ocultos, filtros e carregamento nativo assistido (experimental) | [makerworld-filter.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/makerworld-filter.user.js) |
| Dados pessoais | borra dados pessoais na tela (desligado por padrão) | [dados-pessoais.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/dados-pessoais.user.js) |
| georritmo-links (links do homelab) | chip com Jellyfin, Seerr, Mealie e comparação de voos | [georritmo-links.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/georritmo-links.user.js) |
| Música — pedir no Lidarr | em álbum/artista: leva à tela de adicionar do Lidarr já no item certo | [musica-links.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/musica-links.user.js) |
| Autoscroll | rolagem automática pelo teclado, como no Adobe Reader/SumatraPDF: `Ctrl+Shift+H` liga, `Esc` para, `↑`/`↓` velocidade (passando de zero inverte), `←`/`→` ÷2 ×2, `Espaço` pausa, `R`/`-` inverte; rola o bloco sob o mouse; pílula de velocidade que some sozinha | [autoscroll.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/autoscroll.user.js) |
| Cookies | aceita e fecha avisos de cookies/LGPD | [cookies-aceitar.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/cookies-aceitar.user.js) |
| Unbloat — limpar sites | oculta Shorts, recomendações e banners no YouTube; banners de app, pop-ups e carrosséis nas lojas | [unbloat.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/unbloat.user.js) |
| Instagram — vídeo e feed | barra de progresso em Reels, Stories e vídeos do feed, atalhos, volume lembrado; oculta sugestões, patrocinados e banner do app | [instagram-ux.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/instagram-ux.user.js) |
| Notas integradas | no IMDb, TMDB, Letterboxd, Rotten Tomatoes, Metacritic, OpenCritic, IGDB e RAWG: pílula no canto com as notas que o News Reader já guarda (sem a do próprio site) e, onde o site não mostra, onde assistir no Brasil | [notas-integradas.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/notas-integradas.user.js) |
| News Reader — impressão direta | o botão Imprimir do News Reader envia o PDF direto à impressora de rede (IPP) cadastrada no aparelho; sem impressora, abre a janela de impressão | [news-reader-impressao.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/news-reader-impressao.user.js) |
| Navidrome — letras | faz o botão de letra nativo do player web do Navidrome mostrar também letras `.lrc`/`.yml` ao lado da música; `@match` só `music.georritmo.com` (o endereço da rede local entra pela [regra por aparelho](#sites-extras-por-aparelho)); notas em [docs/navidrome-letras.md](docs/navidrome-letras.md) | [navidrome-letras.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/navidrome-letras.user.js) |
| Zotero — salvar página | salva a página no Zotero com a referência ABNT e os campos que faltam: Zotero de casa, depois o desktop e, por fim, a Web API; `Alt+Shift+Z` em qualquer página | [zotero-salvar.user.js](https://raw.githubusercontent.com/raschagas/userscripts/main/src/zotero-salvar.user.js) |

Os ajustes ficam no próprio gerenciador, por dispositivo (`GM_getValue`). Para ver ou editar à mão:
Violentmonkey → script → aba **Valores**; Tampermonkey → script → **Armazenamento**.

Para desligar um script inteiro: desative-o no painel do gerenciador. Para desligar só num site, use o
item de menu do próprio script (ícone do gerenciador → nome do script).

### Celular

No Android, use o **Firefox** com o **Violentmonkey** (extensões oficiais no Firefox para Android). O Chrome
para Android não aceita extensões. O layout de celular (412 px) de cada script é testado.

### Sites extras por aparelho

O `@match` publicado cobre só sites genéricos. Endereços internos (intranet do trabalho, homelab)
entram por regra personalizada no gerenciador, em cada aparelho, sem editar o script — e sobrevivem
às atualizações automáticas:

- **Violentmonkey**: painel → script → editar → aba **Configurações** (*Settings*) → campo
  **@match rules**, uma regra por linha, com **Mantenha o original** (*Keep original*) marcado para
  continuar valendo nos sites do script.
- **Tampermonkey**: painel → nome do script → aba **Settings** → seção **User matches** (o botão
  abaixo dela adiciona cada regra); deixe marcada a caixa ao lado de **Original matches**.

---

## Filtro de lojas (`shop-filter.user.js`)

Cada anúncio ganha um **círculo** a 12 px do topo e da esquerda da foto (na Amazon em PC, da moldura
quadrada da foto, para os círculos ficarem alinhados na fileira mesmo com selos como "Escolha da
Amazon" ou fotos estreitas): verde = passa, vermelho = reprovado, cinza = sem dados. Ao lado,
opcionalmente, nota e quantidade (`4,8★ · 476`, ou `9,2/10 · 96` em lojas com outra escala).
Reprovados ficam esmaecidos (o véu some ao passar o mouse) ou ocultos; oculto sai da grade inteiro
(o item do contêiner de resultados), e os demais anúncios sobem sem deixar buraco. Patrocinados só
ficam se forem aprovados e ganham o selo azul "patrocinado ✓".

A **pílula** no canto inferior direito mostra a contagem ("4 reprovados · 2 patrocinados ocultos") e
abre o **painel** (PC) ou a **gaveta** (celular, tela com menos de 600 px).

| Ajuste | Padrão | Observação |
|---|---|---|
| Nota mínima | 90% da escala do site (4,5 / 5) | slider de 0 até a escala nativa |
| Avaliações ou vendidos (mín.) | 100 | 0 a 1.000; não aparece no KaBuM, que não mostra quantidade |
| Filtro ligado | sim | desligado remove todas as marcações |
| Ocultar reprovados | não (esmaecer) | |
| Patrocinado só se aprovado | sim | patrocinado reprovado ou sem nota some |
| Mostrar nota e quantidade | sim | |
| Abrir a página do item | sim | só AliExpress: reescreve links de combos/pacotes para `/item/<id>.html`; links sem id (loja, cupom, avaliações), botões (carrinho, favoritos), pedidos e checkout ficam intactos; link com `target="_blank"` abre em nova aba |
| Preencher e carregar mais | sim | só buscas do AliExpress: completa o lote que a página deixou fora do DOM e carrega a próxima página ao chegar ao fim |

Regras do veredito: nota ou contagem ausente não conta (ausente ≠ 0). Com as duas, reprova se
qualquer uma ficar abaixo do mínimo; com uma só, decide por ela; sem nenhuma, fica cinza. Os ajustes
valem **só para o site** em que foram feitos.

Em buscas compatíveis do AliExpress, o filtro lê o lote completo entregue pela própria página e
mostra os produtos ainda ausentes do DOM. Preenche a área visível e carrega páginas seguintes ao
aproximar-se do fim, preservando consulta, ordenação e filtros. Só há uma requisição por vez, com
intervalo mínimo de 1 segundo e timeout de 15 segundos. A continuação pausa após cinco páginas sem
rolagem, três páginas sem novos produtos visíveis ou 500 produtos acumulados. **Continuar** retoma
inclusive um lote parcialmente carregado e amplia o limite em mais 500 quando necessário.

**Pausar** interrompe o carregamento; falhas exigem **Tentar novamente** e nunca são repetidas pela
rolagem. Trocar a URL ou desligar o recurso cancela o trabalho anterior. Quando uma navegação SPA
mantém os dados antigos, a continuação espera um novo lote embutido (recarregar a busca também
resolve); não mistura os resultados. Layout, metadados ou CAPTCHA não reconhecidos preservam a
paginação nativa. Os marcadores de anúncio precisam estar explícitos nos dados recebidos.

A versão 1.2.0 tem testes offline de paginação e cancelamento; a validação visual da continuação
em página real não foi concluída porque o AliExpress apresentou CAPTCHA no ambiente de teste.

A versão 1.2.1 também reconhece os cartões de SuperOfertas (`Deals-HomePage`) e Combos de ofertas
(`BundleDeals2`), no PC e no celular. Reavalia os cartões que a própria página acrescenta ao rolar;
a continuação por páginas numeradas permanece exclusiva das buscas. A versão 1.2.2 corrige
também a grade principal de Combos no desktop, cujos cartões são elementos clicáveis sem links.

## Preço

O painel também aceita preço mínimo e máximo por loja e moeda. Os limites só entram em vigor ao
clicar em **Aplicar** (ou pressionar Enter), e **Limpar** remove o limite daquela moeda. O filtro
usa o preço inicial anunciado; frete, parcelas, descontos, cupons, preço por unidade e preço
riscado ficam de fora. Um cartão sem preço reconhecível não é reprovado por preço.
No momento o leitor reconhece BRL, USD, EUR e GBP; outras moedas ficam sem filtro até que tenham
um formato verificado.

Menu: **Abrir ajustes do filtro** · **Desligar/ligar neste site**.

| Site | Situação |
|---|---|
| AliExpress (PC e celular) | testado em página real em 2026-11-10; ocultar sem buracos na grade conferido em 2026-11-11 |
| Amazon.com.br (PC e celular) | testado em página real em 2026-11-10; círculo alinhado pela moldura da foto conferido em 2026-11-11 |
| KaBuM | testado em página real em 2026-11-10 (sem contagem: filtra só pela nota) |
| Shopee | verificado com o dono logado (a busca exige login; não abre no navegador automatizado). Oculta reprovados (o `li` da grade) e põe o círculo no canto da foto |
| Mercado Livre, Magalu, Americanas, Casas Bahia, Temu, Shein | **experimental**: não abrem no navegador automatizado (login/403); seletores semânticos e por texto, não verificados. Só esmaece (nunca oculta, mesmo com "Ocultar reprovados" ligado; o painel avisa). Com menos de dois anúncios reconhecidos, ou "cartões" que reúnem vários produtos, o script não marca nada. |

## Dados pessoais (`dados-pessoais.user.js`)

Versão 2.1.1. Rolar cancela a revelação por hover. Durante a rolagem, linhas recriadas pelo app são detectadas na próxima pintura. Um só script, com um adaptador por app sobre o mesmo motor (mesmo atalho, mesmo
estado). Desenha caixas com desfoque **por cima** da página — não altera nem envolve o texto, então
funciona em apps reativos. Não borra campos editáveis (a caixa de escrever fica intocada) nem `svg`,
respeita painéis com rolagem e o que está coberto por menus. Na dúvida, borra a mais: deixar escapar é
pior.

**Nomes**

- **Pela estrutura**: no Outlook Web e no Gmail, remetente e destinatários; no Teams, participantes e
  autores. Os nomes achados ali entram num dicionário da página e passam a ser borrados também no
  corpo do texto, inclusive sozinhos ("Abraço, Beltrana").
- **Fallback geral**: duas ou mais palavras com maiúscula (com da/de/do/dos/e), menos meses, dias da
  semana, cargos ("Deputado Fulano Silva" → só o nome), órgãos e lugares ("Câmara dos Deputados",
  "São Paulo"), menus e produtos. Nomes em MAIÚSCULAS, "Sobrenome, Prenome" e "Prenome S." usam a
  lista dos 4.000 prenomes mais frequentes do Censo 2010 do IBGE (via Brasil.IO, `genero-nomes`).
- **Fotos de perfil ficam nítidas por padrão** (e as iniciais no lugar da foto também). Quem quiser
  liga **Borrar fotos de perfil** nos ajustes. QR codes (ex.: tela de login do WhatsApp) e miniaturas
  de anexo com nome sensível são sempre borrados.

**Mensageiros** (WhatsApp Web, Telegram Web `/k` e `/a`, Chatwoot):

- borra o nome de **toda** conversa, de grupo e individual, na lista lateral e no cabeçalho;
- borra **todo** número de telefone, onde aparecer;
- borra a prévia das mensagens na lista lateral;
- **não** borra quem enviou, nem dentro da conversa nem na lateral: o prefixo "Fulano:" da prévia
  fica legível; só o texto depois dele é borrado. Hora e contador de não lidas também ficam.
- O borrão padrão nos mensageiros é **leve (3 px)**; nos outros sites, 6 px. Os ajustes trocam o que
  é borrado na lista: **nome e prévia** (padrão), **só a prévia** ou **só dados** (telefone, e-mail,
  CPF, valores…).
- O Chatwoot é auto-hospedado: o script o reconhece pela estrutura (rota `/app/accounts/<n>/` ou
  componentes do painel), não pelo endereço. Inclua o host do seu Chatwoot como regra `@match`
  pessoal ([Sites extras por aparelho](#sites-extras-por-aparelho)); `app.chatwoot.com` já está
  incluído.

**Padrões**: CPF (inclusive mascarado e sem máscara com "CPF" por perto), CNPJ, RG (só com
"RG"/"identidade"/"SSP"), CNH, título de eleitor, PIS/PASEP/NIS, passaporte, placa (antiga e
Mercosul), data de nascimento com contexto ("nasc.", "nascimento", "DN"), telefones (+55 e
internacionais, com e sem máscara; "61999999999" sozinho ou "fone 6132160000"), `@usuario`, e-mails,
CEP, endereços, valores em R$, agência/conta, cartões, chave Pix aleatória, linha digitável de
boleto, matrícula/ponto/Siape com contexto, IPv4 e anexos com nome sensível (RG, CPF, CNH, laudo,
extrato, boleto…).

**Uso**

- Começa **desligado**. **Alt+Shift+P** liga e desliga (o estado fica salvo). Ligado, mostra o selo
  **🔒 borrando** num canto — aparece nos prints; um clique nele desliga. Canto: valor
  `canto_selo` no gerenciador (`inferior-esquerdo`, padrão; `inferior-direito`, `superior-esquerdo`,
  `superior-direito`).
- Passar o mouse sobre uma caixa revela só aquele item.
- **Ajustes** (engrenagem ao lado do selo, ou **Ajustes do borrão…** no menu; no celular abre como
  gaveta inferior): o que borrar na lista de conversas, a intensidade (1 a 10 px) e **Borrar fotos de
  perfil** (desligado por padrão). Ficam salvos **por site**.

  ![Painel de ajustes no WhatsApp, página de teste com dados fictícios](docs/screenshots/dados-pessoais-ajustes-fixture.png)
- Menu: **Ligar/desligar (Alt+Shift+P)** · **Ajustes do borrão…** · **Nomes extras a borrar…** (lista separada por vírgula,
  ex.: `Fulano, Siqueira`; cada nome vale sozinho, sem sobrenome) · **Nunca neste site** /
  **Voltar a borrar neste site**.
- Roda **só** em: Gmail, Google Contatos, Outlook pessoal (`outlook.live.com`), Outlook Web do
  Microsoft 365 (`outlook.office.com`, `outlook.office365.com`), WhatsApp Web, Telegram Web, Teams
  (`teams.microsoft.com`, `teams.cloud.microsoft`) e Chatwoot em nuvem (`app.chatwoot.com`). Outros
  sites (Outlook da intranet, Chatwoot próprio, homelab): veja
  [Sites extras por aparelho](#sites-extras-por-aparelho).

## georritmo-links — links do homelab (`georritmo-links.user.js`)

Um chip escuro e discreto no canto inferior direito, só quando há algo útil na página (alvo de
44 px no PC e no celular):

| Página | Botões |
|---|---|
| Filme no Letterboxd ou IMDb | **▶ Jellyfin** (busca pelo título) · **+ Seerr** (`/movie/<id TMDB>` quando a página informa o id, senão busca) |
| Receita (JSON-LD `Recipe`, inclusive em `@graph` e listas) | **+ Mealie** (importar por URL) |
| Google Voos (rota na URL: `q=` ou `tfs=`) | **Skyscanner** com a mesma rota e datas |
| Skyscanner (`/transporte/passagens-aereas/…`) | **Google Voos** com a mesma rota e datas |

Sites de receita: TudoGostoso, Receitas Globo, Panelinha, Receiteria, CyberCook, Receitas Nestlé,
Guia da Cozinha, Ana Maria Brogui, Receitas de Comida, Cookpad, Allrecipes, BBC Good Food, Serious
Eats, Simply Recipes, Bon Appétit, Food.com e Tasty. Nunca roda em `camara.leg.br`/`camara.gov.br`.

Endereços (valores do gerenciador, por aparelho; padrão = endereços públicos; um endereço da rede
local também serve):

| Chave | Padrão |
|---|---|
| `jellyfin` | `https://jellyfin.georritmo.com` |
| `seerr` | `https://seerr.georritmo.com` |
| `mealie` | `https://receitas.georritmo.com` |
| `mealieGrupo` | `home` (slug do grupo do Mealie na URL `/g/<grupo>/r/create/url`) |

O "×" esconde o chip na página atual. Menu: **Esconder o chip neste site** (desfazer: apague o host
da chave `esconder`).

## Música — pedir no Lidarr (`musica-links.user.js`)

Em páginas de **álbum ou artista** do MusicBrainz, ListenBrainz, Last.fm, Rate Your Music, Spotify,
Deezer, Discogs, Bandcamp, Album of the Year e Apple Music, um chip no canto inferior direito mostra
(no Bandcamp, só em páginas de álbum; a página do artista lá é a loja e fica sem chip):

| Botão | O que faz |
|---|---|
| + Lidarr | abre a tela nativa **Adicionar** do Lidarr já no item (`lidarr:<MBID>`, ou busca por nome); a edição e o monitoramento são escolhidos lá |
| + artista | em páginas de álbum: abre o artista no Lidarr para escolher álbuns da discografia |
| MusicBrainz | link cruzado para o release-group/artista (ou busca) |

O script **não pede nada sozinho**: nunca chama a API do Lidarr nem guarda a chave dele; só abre páginas.
Também não consulta o Navidrome nem outra biblioteca. Em sites com player fixo embaixo (Spotify, Deezer,
ListenBrainz) o chip sobe para não cobri-lo.

**Configuração por aparelho** (menu do gerenciador → nome do script → *Endereço do Lidarr*): padrão
`https://lidarr.georritmo.com`; vazio = botão some.

**O que vai à rede** (`GM_xmlhttpRequest`, só GET, `anonymous: true` = sem cookies): nas páginas sem MBID
na própria URL (Spotify, Deezer, Last.fm, RYM, Discogs, Bandcamp, Apple), a URL da página vai ao
[web service do MusicBrainz](https://musicbrainz.org/doc/MusicBrainz_API) (`/ws/2/url`, e `/ws/2/release` quando
o link é de um release), que devolve o MBID. No Last.fm, num álbum, vai também a URL do artista, que é a que
o MusicBrainz costuma ligar. Todas as consultas passam por uma fila só (no máximo 1 por segundo); o cache
dura 30 dias e só guarda resultado completo (erro de rede não vai ao cache). Nada mais.

Fontes conferidas: rota `/add/search?term=` e prefixos `lidarr:`/`mbid:` em
[Lidarr v3.1.6.5079](https://github.com/Lidarr/Lidarr/blob/v3.1.6.5079/src/NzbDrone.Core/MetadataSource/SkyHook/SkyHookProxy.cs).
Alternativas prontas avaliadas: [arrsearch](https://github.com/trossr32/sonarr-radarr-lidarr-autosearch-browser-extension)
(busca por nome no Lidarr em MB/Last.fm/RYM) e [Lidarr for MusicBrainz](https://github.com/DanielWTE/lidarr-for-musicbrainz)
(só musicbrainz.org, adiciona por API). RYM e AOTY bloqueiam navegador automatizado (Cloudflare): a leitura
deles é testada em fixture.

## Notas integradas (`notas-integradas.user.js`)

Nas páginas de filme, série ou jogo do **IMDb, TMDB, Letterboxd, Rotten Tomatoes, Metacritic, OpenCritic,
IGDB e RAWG**, uma pílula no canto inferior direito ("NR 62 · 4 notas · onde assistir") abre um painel (PC)
ou uma gaveta inferior (celular) com cada nota que o News Reader já guarda: fonte, crítica ou usuários,
nota como a fonte publica e uma barra de 0 a 100. Cada linha abre a fonte. Sem nota no News Reader, nada
aparece (nem só o "onde assistir"); erro ou resposta inválida do News Reader também não mostra nada. Em
claro e escuro, alvos de 44 px; ao abrir, o foco vai ao botão fechar e `Esc` fecha e devolve o foco à pílula.

- **Sem repetir o site**: a nota do próprio site nunca aparece (o News Reader marca qual é; no Rotten
  Tomatoes somem Tomatometer e Popcorn).
- **Onde assistir no Brasil**, caso a caso, só onde o site não mostra o do Brasil (conferido em página
  real, 2026-11): aparece no **IMDb**, no **Rotten Tomatoes** e no **Metacritic** (mostram serviços dos
  EUA); não aparece no **TMDB** ("Assista agora" já é do Brasil) nem no **Letterboxd** (JustWatch do
  país). Jogos não têm.
- No Letterboxd, a página informa os ids do IMDb/TMDB e o script os envia: o casamento é exato, não por
  nome. Nos demais vale o id ou o endereço da página.
- No Letterboxd e no IMDb a pílula sobe acima do chip do georritmo-links.
- Em sites SPA, ao trocar de página (inclusive voltar/avançar) as notas do item anterior saem antes da
  nova consulta.
- Música ainda não: o endpoint do News Reader só tem filmes, séries e jogos.

**O que vai à rede**: uma consulta `GET <News Reader>/api/reviews/notes?url=<endereço da página sem
parâmetros>` por página (e quando um site SPA troca de página), sem cookies (`anonymous`). O endpoint só
lê o banco do News Reader: nenhuma chave, nenhuma API externa, nenhum texto de resenha.

**Configuração por aparelho** (menu do gerenciador → *Endereço do News Reader…*): padrão
`https://reader.georritmo.com`; o endereço da rede local também serve (o Tampermonkey pede para liberar o
domínio na primeira vez; o `@connect` publicado só lista o público). Vazio = desligado. Menu: *Esconder
as notas neste site* (vale na hora, sem nova consulta, nem pelo menu de endereço; desfazer: *Mostrar as
notas neste site*).

## News Reader — impressão direta (`news-reader-impressao.user.js`)

O botão **Imprimir** do News Reader imprime o artigo direto numa impressora de rede deste aparelho, sem
a janela de impressão. A página não enxerga as impressoras nem imprime sem a janela (`window.print()`
não aceita parâmetros), então o script guarda **por aparelho** (`GM_getValue`) a lista de impressoras
cadastrada em *Configurações → Impressão* do News Reader e envia o PDF que o próprio News Reader gera
por **IPP** (RFC 8011, Print-Job `application/pdf`). Impressora não cadastrada, sem resposta ou que
recusa ⇒ a página abre a janela de impressão (com o formato do modo escolhido).

Defesas (qualquer script da página pode disparar os eventos da ponte, mas não forja `isTrusted`):

- roda no mundo isolado do gerenciador (`@inject-into content`), onde a página não troca `Date.now`
  nem `Element.prototype.closest` para burlar a checagem do gesto;
- trabalho só até 5 s depois de um clique confiável em Imprimir, um clique = um trabalho;
- o PDF vem só da mesma origem e de `/api/print/` (também depois de redirecionamento), com
  `Content-Type: application/pdf` e começando com `%PDF-`;
- sondagem e cadastro só com gesto confiável em *Configurações → Impressão*, um gesto = uma sondagem ou
  um cadastro; só endereços `ipp://`/`ipps://` sem usuário (`@`) nem IPv6 (`[…]`), até 20 impressoras,
  lista revalidada;
- o pedido IPP vai sem cookies; o nome do trabalho é cortado em 255 bytes sem partir caractere;
- resposta IPP estrita: truncada, sem a tag de fim, de outra versão ou com `request-id` diferente falha
  (a página abre a janela) em vez de ficar esperando.

Tempo: a página desiste do trabalho em 30 s e abre a janela de impressão; o script dá 20 s ao PDF e 8 s
ao envio IPP, para responder antes. Se a impressora aceitar o trabalho mas a resposta não chegar a tempo,
a página abre a janela de impressão e o artigo pode sair duas vezes.

`@connect *` porque o endereço das impressoras varia por aparelho; o código só fala com as impressoras
cadastradas e com o próprio News Reader. `@match` só o endereço público; o da rede local entra pela
[regra por aparelho](#sites-extras-por-aparelho). Menu: *Desligar a impressão direta neste site*,
*Esquecer as impressoras deste aparelho*.

**Onde funciona (2026-11-19)**: precisa de impressora de rede que aceite IPP com PDF (IPP Everywhere/AirPrint)
e esteja ao alcance do aparelho.

- **Casa**: não há impressora conectada (nenhum `_ipp._tcp`/`_ipps._tcp` anunciado na rede); o botão
  abre a janela de impressão.
- **Trabalho**: a impressora não foi identificada nem confirmada como IPP direto; vale a janela de
  impressão do navegador (com o formato do `@page`). Se um dia ela aceitar IPP, basta cadastrá-la em
  *Configurações → Impressão* naquele aparelho e usar *Testar*.
- Testado contra uma impressora IPP de bancada (`tests/ipp/`): sondagem, cadastro, Print-Job com
  `sides`/`media`/`print-scaling` e PDF no corpo, e cada recusa acima.

## Cookies (`cookies-aceitar.user.js`)

Clica em "aceitar" nos avisos de cookies e some com eles: OneTrust, Cookiebot, Didomi, Quantcast,
Usercentrics, TrustArc, CookieYes, Complianz, Adopt, Osano, iubenda, Termly, gov.br, Google Funding
Choices, Sourcepoint, consentmanager, Cookie Notice, Klaro, Borlabs Cookie 3, CookieHub, Axeptio,
Moove GDPR e avisos genéricos. Para de procurar após 15 s.

Plataformas acrescentadas na 1.1.0 e como cada seletor foi conferido (2026-11-11):

| Plataforma | Botão clicado | Conferido em |
|---|---|---|
| Google Funding Choices (Privacidade e mensagens) | `.fc-consent-root .fc-cta-consent` ("Consentir") | página real (dicio.com.br, todamateria.com.br, infoescola.com com `?fc=alwaysshow`, parâmetro de prévia da [documentação oficial](https://developers.google.com/funding-choices/fc-api-docs)); clique confirmado |
| Sourcepoint | `button.message-button.sp_choice_type_11` (11 = aceitar tudo; nunca 9 = assinar, 12 = opções, 13 = rejeitar) | página real (spiegel.de, theguardian.com, bild.de; iframe no subdomínio do próprio site); clique confirmado |
| consentmanager | `#cmpbox .cmpboxbtnyes`, inclusive dentro do shadow DOM `#cmpwrapper` | página real (consentmanager.net); clique confirmado |
| Cookie Notice (WordPress) | `#cookie-notice #cn-accept-cookie` | código público do plugin (`includes/frontend.php` no SVN do WordPress.org) |
| Klaro | `.klaro .cookie-notice .cm-btn-success` (aviso) e `.klaro .cm-btn-accept-all` (janela) | página real (klaro.org, aviso; clique confirmado) e código público (`consent-notice.jsx`, `consent-modal.jsx` em klaro-org/klaro-js) |
| Borlabs Cookie 3 | `#BorlabsCookieBox .brlbs-btn-accept-all` | página real (borlabs.io; a caixa só aparece depois de mexer na página); clique confirmado |
| CookieHub | `#ch2-dialog .ch2-allow-all-btn` | página real (cookiehub.com); clique confirmado |
| Axeptio | `#axeptio_btn_acceptAll` dentro do shadow DOM de `#axeptio_overlay > div` | página real (axept.io); clique confirmado (cookies `axeptio_*` gravados) |
| Moove GDPR Cookie Compliance (WordPress) | `#moove_gdpr_cookie_info_bar .moove-gdpr-infobar-allow-all` | código público do plugin (`gdpr-modules/infobar/infobar-buttons.php` no SVN do WordPress.org) |

Pendentes (não entram sem conferência): Ketch (o site oficial só mostrou a janela de preferências,
em que "Accept All" apenas liga os interruptores e não fecha), Real Cookie Banner (devowl.io não
exibiu o aviso no navegador automatizado; classes geradas), Privacy Tools (nenhum site público com o
aviso encontrado), Borlabs 2 (`._brlbs-btn-accept-all`) e o id antigo do consentmanager
(`#cmpbntyestxt`).

- **Aviso genérico** (só na página principal): o botão precisa estar **dentro** de uma caixa fixa ou
  com nome de cookie/consentimento que mencione "cookie" (no id/classe ou num texto curto);
  "privacidade", "LGPD" ou "dados pessoais" sozinhos não bastam. O texto do botão tem de ser um
  aceite explícito ("Aceitar todos", "Aceitar cookies", "Aceito os cookies", "Permitir todos",
  "Accept all", "Allow all"…). "OK", "Entendi", "Prosseguir" só valem quando a própria caixa tem
  "cookie" no id/classe.
- **Nunca clica** em botão de envio (`submit`), em nada dentro de formulário, em diálogo modal que não
  seja de cookies, nem em caixa com campo de texto, senha, CPF ou cartão.
- **Iframes**: só os botões das plataformas conhecidas.
- **Plataformas conhecidas**: só o botão de aceitar daquela plataforma (nunca recusar, fechar,
  assinar ou ajustes); em shadow DOM aberto, só nas plataformas listadas acima.
- Não roda em `sso.acesso.gov.br` (login gov.br) nem em `camara.leg.br`/`camara.gov.br`.
- Diagnóstico: com o valor `debug` = `true` no gerenciador, marca no `<html>` qual regra clicou
  (`data-us-cookies`).

Menu: **Não mexer nos cookies deste site** (desfazer: apague o host da chave `desligado`).

## Unbloat — limpar sites (`unbloat.user.js`)

Oculta por CSS (`display:none`) o que distrai no YouTube e nas lojas. **Nunca clica**, não remove nada
da página e não toca em formulário; desligar uma regra devolve o elemento na hora. Não duplica o
Filtro de lojas: os cartões do resultado da busca ficam por conta dele.

| Site | Regra (menu) | Padrão | O que some | Conferido em página real (2026-11-11) |
|---|---|---|---|---|
| YouTube | Shorts | ligada | prateleira na página inicial e na busca (PC e celular), aba no menu lateral (aberto e recolhido) e na barra inferior do celular, itens de Shorts nos resultados e nas recomendações | sim: prateleiras, abas e itens da busca no celular; itens soltos no PC (`ytd-video-renderer`/`yt-lockup-view-model` com link `/shorts/`) não apareceram na sessão de teste |
| YouTube | Recomendações da lateral (vídeo) | ligada | `#related` ao lado do vídeo (a playlist e o chat ficam) | sim |
| YouTube | Recomendações do fim do vídeo | ligada | tela de fim, cartões finais e grade de sugestões em tela cheia | elementos presentes na página do vídeo; a tela de fim em si não foi exibida no navegador automatizado |
| YouTube | Banners de anúncio, Premium e loja | ligada | anúncio de topo, anúncio no feed e na lateral, prateleira de produtos | sim (anúncio de topo, no feed e na lateral; prateleira de produtos presente oculta) |
| YouTube | Feed da página inicial | desligada | grade de vídeos da página inicial | sim |
| AliExpress | Banners "baixe o app" | ligada | item "Faça o download do aplicativo" do cabeçalho (PC) e faixa "Use o app" (celular) | sim |
| AliExpress | Pop-ups de promoção, cupom e moedas | ligada | pop-up de tela cheia e selo flutuante de promoção | sim (página inicial); a verificação "não sou um robô" nunca é ocultada |
| Amazon.com.br | Carrosséis patrocinados fora do resultado | ligada | carrossel "Ofertas do dia · Patrocinado" e faixa de anúncio no fim da lista (o resultado patrocinado continua com o Filtro de lojas) | sim (PC e celular) |
| Amazon.com.br | "Vistos recentemente" e recomendações do rodapé | ligada | bloco `#rhf` acima do rodapé | sim |
| Amazon.com.br | Pop-up de login/ofertas (celular) | ligada | folha "Ofertas exclusivas e compra mais rápida" | sim |
| Mercado Livre | Banners "abra o app" | ligada | folha "Abra o app e ganhe" (celular; devolve a rolagem da página) e faixa do rodapé | sim (página inicial) |
| Mercado Livre | Faixas de anúncio | ligada | faixas de anúncio (`section.adn`) | sim (página inicial) |

Busca do Mercado Livre: bloqueada no navegador automatizado (verificação de conta); carrosséis da
busca ainda não têm regra. Banners de Premium/"mealbar" do YouTube não apareceram na sessão de teste
e ficaram de fora.

Menu do gerenciador: uma entrada por regra (`✓ … (oculto)` / `✗ … (visível)`; clicar alterna na hora
e fica salvo) e **Desligar neste site** / **Ligar neste site**. Na página de Shorts e na aba Shorts de
um canal os Shorts não são ocultados. Nunca roda em `camara.leg.br`/`camara.gov.br`, nem se for
acrescentado por regra extra do gerenciador.

Valores no gerenciador: `regras` (por site e regra, `true` = ocultar) e `desligado` (hosts separados
por vírgula).

## Instagram — vídeo e feed (`instagram-ux.user.js`)

Versão 1.0.1, só em `https://www.instagram.com/*`. Sempre ligado, sem elementos novos na página; ajustes no menu do gerenciador.
Não acrescenta nenhum elemento (só um estilo), nem selos, botões ou pílulas. Tudo se ajusta pelo menu do gerenciador (`✓`/`✗`, salvo no valor
`ajustes`). Reels e Stories continuam lá; nada é clicado nem removido do DOM.

| Função (menu) | Padrão | O que faz |
|---|---|---|
| Barra de progresso nos vídeos | ligada | Reels, Stories e vídeos do feed usam os controles nativos do navegador. Só a faixa inferior (~48 px) da camada que o Instagram põe por cima do vídeo é liberada, e ali a barra nativa aparece e recebe clique/arrasto; o resto do vídeo continua com os toques do Instagram (pausar, avançar Story). Controles do Instagram dentro da faixa (botão de som, música/legenda do Reel, campo de resposta do Story) continuam visíveis e tocáveis: a faixa encolhe para o lado livre ou, sem lado largo o bastante, não é liberada naquele vídeo. Vídeo cortado pela borda inferior da tela fica sem faixa até caber; vídeo mais alto que a tela ganha a faixa assim que o fundo entra, ainda na rolagem, e a perde quando ela sai pelo topo. Os controles nativos ficam ligados só nos vídeos visíveis na tela e são restaurados (`controls`, PiP, `controlsList`) quando o vídeo sai dela. Desligar devolve `controls`, PiP e `controlsList` ao que eram. Ocultos: tela cheia, menu ⋮, legendas e o botão de play central; ficam tempo, play, mudo e volume |
| Atalhos | ligados | ←/→ ±5 s, `,`/`.` velocidade −/+0,25× (0,25× a 3×), `M` mudo. Com um diálogo aberto (Story, post) valem só para o vídeo dele: num post de foto aberto não fazem nada e a tecla segue para o Instagram; sem diálogo, o vídeo mais visível. Num Story de vídeo, ←/→ buscam dentro do vídeo (não trocam de Story). Ignorados em campos de texto |
| Lembrar volume e mudo | ligado | grava volume/mudo quando **você** muda (valor `som`) e aplica a cada vídeo novo, uma vez; sem gesto na página não tira o mudo (o navegador pausaria o autoplay) |
| Ocultar "Sugestões para você" | ligado | blocos de sugestões no feed e na lateral, e posts "Sugerido para você" |
| Ocultar patrocinados | ligado | posts (`article`) com o rótulo exato "Patrocinado"/"Sponsored" no cabeçalho, perto do autor (antes da mídia); na legenda não conta, e nada dentro de um diálogo é ocultado. Marcas são reavaliadas quando o post é reciclado e a cada troca de página |
| Ocultar banner "abrir no app" | ligado | faixa fixa "Abrir app"; no cabeçalho do celular, só o botão "Abrir aplicativo" |
| Abrir direto em Seguindo | desligado | `/` vira `/?variant=following` (também ao voltar para o início sem recarregar); no máximo uma vez a cada 10 s por aba, e nunca logo depois de sair da página que o próprio script abriu (sem laço se o Instagram tirar o `variant`) |

Detecção por estrutura, `aria`/`role` e texto exato, nunca por classes geradas; o que é encontrado
recebe um atributo `data-us-ig-*` e some por CSS. Um `MutationObserver` com debounce (100 ms depois da última
mudança, no máximo 500 ms depois da primeira) + momento ocioso (`requestIdleCallback`, teto de 50 ms) reage a vídeos e posts novos, e a troca de página sem recarregar é percebida pela
Navigation API, `popstate` e `history.pushState` (sem polling). O script não anima nada.
Na rolagem nada é varrido por evento de `scroll`: `IntersectionObserver`s dizem quais vídeos estão na
tela e quando a faixa passa a caber ou deixa de caber; o furo (relativo à camada) acompanha a rolagem
sem recálculo, e só o vídeo cuja faixa mudou, o que teve mutação no próprio post e, uma vez, os
visíveis quando a rolagem para são recalculados. O plano de um vídeo é descartado quando ele sai da
tela. `python3 tests/bench_instagram.py [outra-versão.user.js]` mede a rolagem infinita
(`tests/fixtures/instagram-feed-infinito.html`): tempo no script, layouts, chamadas a
`elementsFromPoint`/`getBoundingClientRect`, tarefas longas e quadros.

Conferido em página real (2026-11-17, deslogado, Reel público de conta institucional, PC 1366×768 e
celular 412×915): a faixa inferior chega ao vídeo e a barra nativa avança/volta pelo clique e pelo
toque. Stories, feed, sugestões e patrocinados exigem login: validados só em
fixture (`tests/fixtures/instagram-*.html`), falta conferir no navegador do dono.

Limites conhecidos: onde um controle do Instagram ocupa a faixa toda (campo de resposta do Story no
celular), aquele vídeo fica sem barra nativa (há os atalhos); no celular logado, se a barra de navegação inferior
cobrir o fim do vídeo, ela não é recortada e pode esconder a barra nativa. O interstício "Assista a este reel no app" do
celular deslogado não é tocado (pede clique).

---

## Zotero — salvar página (`zotero-salvar.user.js`)

Substitui o Zotero Connector. Não faz nada até ser acionado: `Alt+Shift+Z` ou o item **Salvar no
Zotero** do menu do gerenciador salvam direto em qualquer página. O atalho e os botões só respondem a
teclas e cliques reais: uma página não consegue disparar a gravação sozinha, e o script roda isolado
dela (`@inject-into content`, `@sandbox DOM`, painel em shadow root fechado). O **botão redondo "Z"** no canto
inferior direito aparece só em páginas com DOI, `citation_*`, ISBN ou PDF e abre antes uma prévia
(tipo, título, autores, coleção e o que vai faltar para a ABNT). Ponto verde no botão: a página traz
tudo o que a ABNT pede; cinza: vai faltar algo.

Na hora de salvar, o script lê só o que a página declara (`citation_*`, Dublin Core, JSON-LD, COinS,
DOI na URL ou no texto, ISBN, texto selecionado e o link do PDF) e tenta, nesta ordem:

| Destino | Como | Referência ABNT |
|---|---|---|
| Zotero de casa | `POST /save` com a captura; ele completa os dados, evita duplicata e grava. Se o `/save` ficar sem resposta (erro de rede ou tempo esgotado), o script para e pede para conferir a biblioteca (pode ter gravado), sem tentar os outros destinos; `/health` fora do ar ou resposta HTTP de erro passa ao desktop | a do Zotero, com a lista do que falta |
| Zotero desktop | aberto no próprio PC: `/connector/ping` e `/connector/saveItems` com o mesmo item (o desktop baixa o PDF). Se o `saveItems` ficar sem resposta (erro de rede ou tempo esgotado), o script para e pede para conferir a biblioteca, sem tentar a Web API; desktop fechado passa à Web API | montada no script com os mesmos dados |
| Web API (zotero.org) | chave privada do aparelho; antes de criar, uma busca por identificador (DOI, ISBN, URL), parando no primeiro que casar (ISBN-10 ou 13, qualquer um dos guardados no item). Se nenhuma busca responder, cria e avisa que não deu para conferir duplicata. Se a criação ficar sem resposta, pede para conferir a biblioteca; se o anexo ou a nota ficar sem resposta, avisa que pode não ter sido gravado. PDF como link | a do Zotero (estilo ABNT) |

O painel diz em qual destino salvou, por que os anteriores falharam, mostra a referência com
**Copiar ABNT** e os campos que nenhuma fonte trouxe. No desktop e na Web API, o item incompleto ganha a
tag `abnt-incompleto`; o Zotero de casa devolve a própria lista do que falta. Quando o Zotero não devolve
a referência formatada, o painel avisa que ela foi montada aqui. Nada é inventado: campo sem fonte fica
vazio. Só links `http`/`https` viram anexo PDF. A coleção escolhida fica lembrada por site (chave e nome);
a chave só vale no destino de onde veio a lista, os outros procuram a coleção pelo nome. Se ela não
existir no destino que salvou, o painel avisa e o item fica na biblioteca. Lista de coleções da Web API
com alguma página falhando não é usada nem guardada. Fechar o painel durante o salvamento não o
interrompe: reabrir pelo botão mostra o progresso e, depois, o resultado ou o erro. O link **Abrir no Zotero**
aparece só para itens gravados pela Web API.

Menu do gerenciador: **Configurar chave da Web API** (criada em zotero.org/settings/keys, com escrita;
fica só no `GM_getValue` do aparelho, nunca no código) e **Mostrar/ocultar a pílula neste site**.
O endereço do Zotero de casa pode ser trocado no valor `bridge_url`. No Edge e no Chrome, o leitor
de PDF embutido não executa userscripts: abra a página do artigo ou use o Firefox.

## Testes

Requisitos: Node ≥ 18, Python 3 com `pytest` e `playwright` (Chromium).

```bash
cd tests
python3 -m pytest -q          # offline: sintaxe, cabeçalhos, escopo e fixtures
python3 fixture_shots.py      # prints das fixtures em docs/screenshots/
python3 smoke_real.py         # páginas reais (rede); resumo em docs/screenshots/smoke-resultados.json
```

- `test_static.py`: `node --check`, cabeçalho (namespace, versão, `@downloadURL`/`@updateURL`,
  grants mínimos, sem `@require`, rede restrita à continuação AliExpress, ao MusicBrainz e aos destinos do Zotero) e escopo de `@match`/`@exclude` por um verificador
  próprio (`matchpattern.py`), inclusive que o `@match` de dados pessoais só tem sites genéricos.
- `test_shop_filter.py`: escala 5 e 10, patrocinado aprovado/reprovado/sem nota, ocultar/esmaecer,
  sliders e toggles mudando o resultado e persistindo após recarregar, rolagem infinita, nó
  reaproveitado, combos do AliExpress (loja, cupom e botão de carrinho intactos; `_blank`), sites
  experimentais só esmaecem, vitrine com vários produtos rejeitada, relógio que muda 1×/s sem
  revarrer, `position` só em cartão `static`, gaveta no celular (alvos ≥ 44 px), claro/escuro.
- `test_dados_pessoais.py`: caixa de correio e app reativo (0 erros, rascunho intacto, nada fora do
  painel), negativos (RG sem contexto, `svg`, editáveis), revelar no hover, "nunca neste site",
  espera máxima com re-render contínuo, nada fora da viewport, troca do `<body>`.
- `test_cookies.py`: cada plataforma acrescentada na 1.1.0 clica só no aceitar e, sem ele, não clica
  em nada; shadow DOM oculto ignorado; Sourcepoint em iframe; OneTrust, aviso genérico em caixa com "cookie" no id, id genérico (oculto e fora
  de aviso ignorados), negativos (login com CPF e `submit`, pagamento, compartilhamento de dados,
  cabeçalho fixo, formulário com "OK", caixa com senha), iframes só com plataformas conhecidas,
  aviso tardio, parada aos 15 s, marca de diagnóstico só com `debug`, exclusão por site.
- `test_unbloat.py`: em cada site, regra ligada oculta, desligada mostra, nada fora do escopo some,
  nada é clicado; menu alterna ao vivo e persiste; desligar no site remove o estilo; página de Shorts
  e navegação sem recarregar do YouTube; rolagem devolvida no Mercado Livre; verificação de robô do
  AliExpress intacta; nada na Câmara nem fora dos sites.
- `test_instagram_ux.py`: barra de progresso (controles ligados, faixa inferior chega ao vídeo e o
  resto continua com o Instagram, inclusive no Story, nenhum elemento novo, sem laço de mutações),
  controles do Instagram na faixa continuam tocáveis (botão de som, link de música do Reel, campo de
  resposta do Story no celular), vídeo reciclado para outro post e vídeo cortado pela borda inferior
  desfazem o recorte, controles nativos só nos vídeos na tela e restaurados ao sair, rolagem contínua
  sem varredura e o carregador da rolagem infinita intacto, plano descartado quando o vídeo sai da tela
  (controle novo na faixa ao voltar), vídeo mais alto que a tela com furo durante a rolagem (entrando
  por baixo e por cima, desfeito ao sair pelo topo), texto mudado no post recalcula o furo, marca dentro
  de um nó pendente reavaliada, debounce com teto, desligar e religar pelo menu ao vivo e após recarregar sem
  itens duplicados (menu simulado como Violentmonkey e como Tampermonkey), PiP e `controlsList`
  restaurados, atalhos e campos editáveis, post de foto aberto não mexe no vídeo do feed, volume
  lembrado entre vídeos sem gravar as próprias mudanças, sem regravar valor igual, sem zerar volume
  inválido nem tirar o mudo sem gesto, limpeza (inclusive em conteúdo novo, reciclado, só no
  cabeçalho e com regra desligada), Seguindo por carga, por SPA e sem laço, nada fora do Instagram. O vídeo
  de teste (`instagram-video.webm`) é sintético (barras de cor do ffmpeg).
- `test_zotero_salvar.py`: botão só em artigo, livro e PDF (nada na página comum, nenhuma requisição
  antes do gatilho), prévia sem salvar, captura enviada ao Zotero de casa (DOI dos metadados vence o
  do texto, seleção, PDF, coleção lembrada), ABNT de fora sanitizada, queda para o desktop (casa fora
  do ar ou com erro) e para a Web API (desktop fechado), duplicata sem criar item, chave só no
  zotero.org, gaveta no celular com alvos de 44 px.
- `test_notas.py`: parâmetros enviados (ids do Letterboxd, `media=tv` em série), nota do próprio site
  omitida, onde assistir só nos sites sem o bloco do Brasil, sem nota/ambíguo/só a própria/só onde assistir
  = nada na página, HTTP 500 e JSON inválido = nada e sem erro de página, resposta como texto (nunca HTML)
  e `javascript:` nunca vira link, endereço vazio desliga, endereço da rede local, pílula acima do chip do
  georritmo-links, painel e gaveta (alvos ≥ 44 px inclusive o link de onde assistir, foco no fechar, `Esc`
  pelo teclado devolve o foco à pílula), troca de página em SPA (notas antigas saem antes da resposta) e
  voltar/avançar, esconder no site (o menu de endereço não reativa).
- `test_impressao.py`: o script no Node contra `tests/ipp/mock_printer.py` (127.0.0.1): recusas sem gesto,
  um gesto = uma sondagem/um cadastro, só `ipp(s)://` sem usuário nem IPv6, só PDF do News Reader (inclusive
  depois de redirecionamento), lista revalidada, resposta IPP truncada, só com o cabeçalho de 8 bytes, sem a
  tag de fim ou com `request-id` diferente, POST sem cookies em `Blob`, nome do trabalho ≤ 255 bytes com
  título longo acentuado, Print-Job completo.
- `test_links.py`: Letterboxd (TMDB), IMDb, receitas em `@graph`/lista, Google Voos (`q` e `tfs`) ⇄
  Skyscanner, SPA mudando a rota, sem rota na URL não lê o texto da página, alvo de 44 px no PC e
  no celular.

As fixtures ficam servidas nos hosts reais por `route()` do Playwright, para o script escolher o
adaptador pelo host como faria no navegador. O adaptador `loja-exemplo.invalid` (escala 0–10) só
existe para os testes; o `@match` nunca injeta nesse host.

## Imagens

`docs/screenshots/`: páginas reais em PC (1366×768) e celular (412×915) e fixtures com dados
fictícios (borrão, escala 0–10, painel escuro).

## Novos scripts 1.0.0

- [YouTube — continuar assistindo](https://raw.githubusercontent.com/raschagas/userscripts/main/src/youtube-continuar.user.js): Confirma somente o aviso de inatividade do YouTube.
- [Reddit — idioma original](https://raw.githubusercontent.com/raschagas/userscripts/main/src/reddit-clean.user.js): Remove tradução automática; old.reddit opcional no menu.
- [Google — links diretos e Web opcional](https://raw.githubusercontent.com/raschagas/userscripts/main/src/google-clean.user.js): Preserva respostas por IA; oferece Web no menu e limpa links de resultados.
- [Amazon — link limpo e Keepa](https://raw.githubusercontent.com/raschagas/userscripts/main/src/amazon-links.user.js): Oferece link do produto sem parâmetros e consulta ao Keepa somente por clique.

Reddit mantém a interface atual por padrão; a opção old.reddit persiste no gerenciador. Google mantém a busca normal e a IA; Web só abre por escolha no menu. Amazon só mostra os links na página de produto (.com.br); nenhuma consulta ao Keepa ocorre antes do clique. YouTube confirma apenas o diálogo reconhecido de inatividade, sem retomar pausas manuais. Implementações originais, sem código copiado das propostas anteriores. Verificação em fixtures não substitui aceitação no Edge e nos aplicativos reais.

## MakerWorld (`makerworld-filter.user.js`)

**Experimental, publicado por solicitação do dono sem sessão no site real.** Validado em fixtures
Playwright, não em páginas reais: o acesso automatizado retornou Cloudflare 403. Nenhuma instalação
no navegador do dono foi feita. Ações ficam no menu “Ocultar” do cartão; ajustes ficam na pílula,
com painel no PC e gaveta no celular. Cores, véu e alvos seguem o filtro de lojas.

- Ocultar modelo ou criador persiste no gerenciador por dispositivo; desfazer último ocultamento
  e restaurar por nome/ID ficam no painel. Criador sem ID numérico reconhecível não ganha ação.
- Palavras no título: uma por linha, trechos literais, sem distinguir maiúsculas ou acentos.
  Curtidas/downloads mínimos: 0 por padrão. Apenas métricas explicitamente rotuladas são lidas;
  números sem rótulo ficam desconhecidos, nunca viram zero. Não é filtro de nota de impressão.
- Reprovados recebem véu por padrão; “Ocultar reprovados” remove-os da grade. Dados ausentes
  permanecem visíveis. Configurações inválidas voltam aos padrões seguros.
- Carregamento assistido começa ligado: aciona apenas um botão nativo inequívoco “Load more”,
  “Show more models”, “Carregar mais” ou “Mostrar mais modelos” dentro de `main`, perto da
  viewport. Aguarda modelos novos, pausa após três lotes consecutivos sem resultado visível ou
  após 12 segundos sem progresso. “Continuar” permite uma nova tentativa. Não faz chamadas de API
  nem navega páginas numeradas. **Rolagem infinita que o site já executa permanece nativa**;
  a pausa e o toggle controlam apenas os cliques do script, não requisições iniciadas pelo site.
- Home, busca, categorias, criadores e coleções usam o mesmo reconhecedor de cartões.
  `.js-design-card` e artigos semânticos com imagem e um único ID de modelo são candidatos;
  layouts desconhecidos ficam intactos. Esses tipos de página não foram verificados ao vivo.
- Desligar remove observadores, temporizadores e marcações. Para religar, use o menu Violentmonkey.

O seletor `.js-design-card` e o caminho de título foram conferidos como pistas no
[código público MakerWorld Enhancements](https://github.com/JMcrafter26/userscripts/blob/main/makerworld-enhancements/makerworld-enhancements.user.js);
não foi incorporado código desse projeto. Os testes sintéticos cobrem comportamento, não
confirmam compatibilidade atual do DOM. Imagens `makerworld-fixture-*` usam dados fictícios.

Para recuperar a página: desligue o script no menu ou no gerenciador. Os ajustes ficam preservados.
A primeira versão não substitui nenhum script existente.
