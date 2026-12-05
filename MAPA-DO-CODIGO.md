# Mapa do código — `index.html`

> Onde cada coisa mora e o que liga o quê. Feito em 24/09/2026 na v8.8.0;
> conferido linha a linha na v8.16.1 e atualizado em 10/10/2026 na v8.26.0. Os números de
> linha envelhecem; os **títulos de seção** não — procure pelo título quando a
> linha não bater.
>
> Este documento responde "quero mexer em X, onde encosto?". O **porquê** de
> cada decisão está na `MEMORIA-DO-PROJETO.md` (o `CLAUDE.md` é o resumo), e o histórico no `LOG-ALTERACOES.txt`.

---

## 1. As três camadas do arquivo

| Camada | Tamanho | Onde |
|---|---|---|
| CSS | 1754 linhas | um `<style>` no `<head>` |
| Markup | 567 linhas | `<body>`: duas telas inteiras |
| JS | 5448 linhas | um `<script>` no fim do `<body>` |

**43% do arquivo são comentários** (~186 KB de 434 KB, medido na v8.26.0). É proposital: eles são a
memória do projeto. Não afetam o desempenho — o GitHub Pages serve comprimido, e
o navegador descarta comentário no parse.

⚠️ **Duas telas no mesmo arquivo.** `.app` é o escritório; **`#modoCampo`** é a
tela do técnico. Quem decide qual aparece é `modoCampoAtivo`, calculado uma vez
a partir do `#` da URL. O que é só do escritório fica em **nove blocos**
`if (!modoCampoAtivo){...}` espalhados pelo script — o resto (funções, leitura
do link, tela do campo) é comum às duas telas.

---

## 2. Sequência de arranque (a ordem importa)

```
1. <head> script curto        → data-tema, data-vidro, data-janelas, data-leve
                                ANTES da primeira pintura (senão a tela salta)
                                (o <link rel="icon"> em data-URI mora logo abaixo
                                do <title>, antes disso — v8.24.1)
2. CSS                        → lê esses quatro atributos do <html>
3. <script> principal:
   3.1 const VERSAO           → preenche os selos .versao das duas telas
   3.2 map = L.map(...)       → só se !modoCampoAtivo
   3.3 iniciarTecnicos()      → cria a aba 1; o estado dela SÃO as globais
   3.4 aplicarTema(...)
   3.5 arranjo = arranjoGuardado() || arranjoNormal()
                                 ↑ o salvo manda; o normal é o fallback, e
                                   acima de 1600px ele já põe m3 e m4 na
                                   coluna 2 (abreEmDuasColunas, v8.19.0)
   3.6 aplicarArranjo()       → põe os módulos nas colunas ou nas janelas
   3.7 aplicarModoJanelas / aplicarIma / aplicarModoLeve  → acertam os ícones
   3.8 base guardada volta    → importClients() → oferecerRetomarDia()
```

⚠️ **O `<head>` script é o único fora do bloco principal, e é de propósito.** Os
quatro atributos precisam existir antes de o navegador pintar. O modo leve é
aplicado **por último** ali dentro, porque ele manda no vidro e nas janelas.

---

## 3. "Quero mexer em…" → onde encostar

| Se você quer mexer em | Procure a seção | Função que faz o trabalho |
|---|---|---|
| tema claro/escuro | `Modo noturno (v3.3)` | `aplicarTema(tema, salvar)` |
| qual fonte usar num texto novo | (regra, não função) | número/código/endereço = JetBrains Mono; palavra = Inter (v8.21.0) |
| qual TAMANHO usar num texto novo | (regra, não função) | escritório: 10,5 dado miúdo · 11,5 rótulo · 13 conteúdo · 20 número (v8.23.0). A tela do campo tem escala própria, maior |
| um botão de ícone novo | `.btn-lista` / `.btn-icon` no CSS | (regra) 34×36px, ícone 16px/1,7, `--text` em repouso, hover = borda teal + fundo, âmbar quando ligado; 40px no toque (v8.23.2) |
| **botões do cabeçalho / menu "Exibição"** | `Menu "Exibição" (v8.25.0)` no JS; `Cabeçalho: dois botões com NOME (v8.25.0)` no CSS | `abrirExibicao`, `atualizarPontoExibicao` (o ponto âmbar), `atualizarBotaoArranjo` (a linha "Guardar"). ⚠️ cada linha do menu guarda o `data-*-btn` de antes: quem liga o comando é a função `aplicar…` de sempre |
| um comando novo no menu "Exibição" | (regra, não função) | uma `<button class="exib-lin">` com ícone, `<b>` nome, `<small>` frase e `<span class="sw">` (interruptor, com `role="switch"`) ou `<span class="acao">` (ação). Sem `title`: a explicação é a frase |
| vidro ligado/desligado | `Vidro ligado ou desligado (v8.2.0)` | `aplicarVidro(lig, salvar)` |
| **modo leve** | `Modo leve (v8.7.0)` | `aplicarModoLeve(lig, salvar)` |
| janelas livres | `Janelas livres (v8.4.0)` | `aplicarModoJanelas`, `aplicarJanelas` |
| ímã de alinhamento | dentro de `Janelas livres` | `aplicarIma(lig, salvar)` |
| abas de técnico | `Um roteiro por técnico, em abas (v8.5.0)` | `renderAbas`, `trocarTecnico` |
| pendências | `Pendências: entregas em aberto (v8.36.0)` (logo antes dos tipos de serviço) | `abaPendencias` (a aba, desenhada por `renderAbas`), `abrirPendencias`, `pendRender` + `pendRenderResultados` (a gaveta `#gavetaPend`), `pendDesenharNoMapa`, `pendLancar`, `pendSugerir` (k-médias, `pendEquilibrar`), `pendCiclar`/`pendCliqueNoCliente`, `pendMandar` (via `trocarTecnico(i, depois)`/`adicionarTecnico(depois)`), `pendEntregue`/`pendExcluir`/`pendBaixaDoTecnico`/`pendDesfazerUltima` (pilha `pendDesfazer` com o inverso de cada ação, v8.37.0; `pendReabrir`), `pendClasseIdade`/`pendMarcaCor` (contraste no tema claro, v8.37.0), `pendDono` ("na rota de", calculado), `pendAtualizar` (chamada em `renderStopsList`) |
| inverter a ordem | `Inverter a ordem (v8.35.0)` (logo antes do botão "Nesta ordem") | `atualizarBotaoInverter` (apagado com ★ ou menos de 2 paradas; chamada em `renderStopsList`), clique em `#inverterBtn` → `tracarNaOrdemAtual` |
| zerar o roteiro | `Zerar o roteiro (v8.34.0)` (logo antes dos tipos de serviço) | `zerarRoteiro`, `desarmarZerar`, `atualizarBotaoZerar` (apagado sem paradas; chamada em `renderStopsList`), `zerarArmado`/`zerarDono` (dois toques, presos ao técnico) |
| cor de cada técnico | `A cor de cada técnico (v8.33.0)` (logo depois de `renderAbas`) | `PALETA_TECNICO`/`NOMES_COR`, `abrirPaletaCor`, `fecharPaletaCor`, `trocarCorDoTecnico` |
| efeito ao trocar de aba | `A passagem ao trocar de técnico (v8.14.0)` | `passagemLigada`, `animarTrocaDeAba`, `escalonarCascata` |
| km do dia | `Quilometragem do dia (v8.8.0)` | `resumoDoDia`, `atualizarResumoDia` |
| apagar/esconder bolinhas fora da viagem | `O que o mapa mostra dos clientes (v8.15.0)` | `aplicarFocoNaRota`, `atualizarBotaoFoco`, `RECADOS_FOCO` |
| mapa da tela do campo | `O mapa da tela do campo (v8.16.0)` | `montarMapaCampo`, `atualizarPinosCampo`, `alternarMapaCheio`, `enquadrarMapaCampo`, `cortarTrajeto` + `acenderTrechoCampo` (o trecho até a parada da vez, v8.32.0) |
| o trajeto dentro do link | `O trajeto dentro do link (v8.16.0)` | `simplificarLinha`, `codificarLinha`, `decodificarLinha` |
| restaurar o planejamento | `O planejamento do dia sobrevive…` | `salvarDia`, `restaurarDia` |
| carregar o `.umap` | `Upload / parse GeoJSON` | `lerUmap`, `importClients` |
| checklist de clientes | `Checklist + stops UI` | `renderChecklist`, `semAcento` (busca sem acento, v8.24.0) |
| feriados, pontos facultativos e festas | `Dia da rota, feriados e datas festivas (v8.27.0)` | `DATAS_FIXAS` (a tabela; conferir todo ano), `NIVEIS_ATIVOS` (desde a v8.28.0 só `'fechado'` e `'facultativo'` — este, só o Carnaval), `datasMoveis`/`pascoa`, `eventosDoDia`, `eventosDaParada`, `diasDaRota`, `municipioDaParada` (Nominatim, 1 por vez), `atualizarAvisosDoDia`, `pintarAvisosNasParadas` |
| a aparência de linha do checklist | `.checklist` / `.grupo` / `.check-row` no CSS | (regra) fio entre linhas, filete na cascata — sem cartão por linha (v8.22.0) |
| a aparência de linha da ordem da viagem | `.stops` / `.stop-row` no CSS | (regra) fio em `border-top`; o cartão só em `.arrastando` (v8.22.1) |
| lista de paradas (ordem) | `Arrastar para reordenar (v3.8)` | `renderStopsList` |
| tipos de serviço | `Configuração dos tipos de serviço` | `renderTiposPainel` |
| parada avulsa | `Parada avulsa (v7.0.0)` | `criarParadaAvulsa`, `novoPontoAvulso`, `renomearAvulsa` (troca o nome na base **e nas cópias de todas as abas**, v8.26.0) |
| origem | `Origin` / `Origem padrão salva` | `setOrigin` (desfaz a rota quando a coordenada muda e devolve se havia uma, v8.26.0), `lerOrigemPadrao` |
| traçar / otimizar | `Routing` | `tracarNaOrdemAtual`, `drawResult`, `prepararEnvio` |
| qualquer coisa que espere a rede e depois escreva na viagem | `O que foi pedido ao serviço de rotas` | `retratoDoPedido`, `pedidoMudou` — tirar o retrato antes do `await` e conferir depois (v8.26.0) |
| reencontrar na base uma parada guardada | `Reencontrar na base uma parada guardada` | `indicePorCoordenada`, `acharNaBase` (coordenada, com desempate por id e por nome + cliente, v8.26.0) |
| efeito ao traçar | `Efeito ao traçar a rota (v8.0.0)` | `efeitoLigado`, `animarNumero` |
| trechos da rota (um aceso por vez) | `Trechos da rota (v8.31.0)` (logo antes de `drawResult`) | `prepararTrechos` (geometria dos `legs`/`steps` do OSRM), `aplicarTrecho`, `selecionarTrecho`, `ativarTrechos` (fim do desenho), `atualizarTrechoNav`, `OPAC_ROTA_FUNDO`/`PESO_ROTA_FUNDO`, `aplicarModoTrechos` (a linha "Um trecho por vez" do menu Exibição; desligado por padrão), `apagarForaDoTrecho` + `OPAC_FORA_DO_TRECHO` (as bolinhas fora das duas pontas do trecho apagam, v8.33.0) |
| clicar na parada e ir até ela | `Centraliza um ponto na parte visível` | `centralizarVisivel`, `verParadaNoMapa`, `DUR_VOO_PARADA` |
| mover módulos entre colunas | `Arrastar um módulo pela alça…` | `destinoDoModulo`, `moverModulo` |
| quantas colunas existem e quantas cabem | `COLUNAS` / `LOCAIS` (v8.30.0) | `COLUNAS` (g1…g5), `LOCAIS`, `normalizarLocais` (sem buraco), `cabeNovaColuna`, `proximaColunaLivre`, `colunasNaFila` (a que não cabe aparece na última visível) |
| ordem em que os módulos nascem | `MODULOS` / `ORDEM_PADRAO` | `arranjoNormal` |
| padrão de uma ou duas colunas | `O padrão de abertura depende do TAMANHO DA TELA` | `LARGURA_DUAS_COLUNAS`, `abreEmDuasColunas`, `textoDoArranjoNormal` |
| abrir/fechar o Roteiro | `O Roteiro nasce fechado (v8.18.0)` | `roteiroAberto`, `aplicarRoteiroRecolhido` |
| recolher os outros módulos (só na beta, beta.24) | `Recolher qualquer módulo (8.38.0-beta.24)` (logo depois do Roteiro) | `MODULOS_RECOLHIVEIS`, `aplicarModulosRecolhidos`, `alternarModuloRecolhido` (chevron criado pelo JS; refaz o arranjo e a divisória 3↔4) |
| minimizar uma coluna (o painel ou a 2…6) ou todas (só na beta, beta.26) | `Minimizar colunas (8.38.0-beta.26)` (logo depois do recolher módulos) | `atualizarColunasMinimizadas` (faixa `.faixa-coluna` com "—" no topo de cada coluna, linguetas em `#linguetasColunas`; chamada no fim de `aplicarArranjo`), `minimizarColuna`, `minimizarTodas` (linha "Minimizar painel e colunas" do menu Exibição); classes `min-painel`, `min-g1`… no body; só tela ≥761px |
| gaveta de pendências recolhida na lingueta (só na beta, beta.24) | `Gaveta RECOLHIDA na borda` (antes de `abrirPendencias`) | `pendRecolher`, `pendAtualizarLingueta`, `pendRecolhida` (cartão sai por `visibility`; lingueta some em tela estreita) |
| o "?" do envio e o aviso de formato | `O estado do formato mora no PRÓPRIO "?"` | `atualizarResumoDoEnvio` |
| alturas dentro das colunas | `Espaço dividido entre os módulos 3 e 4` | `alturasGuardadas`, `atualizarModulosNasColunas` |
| link do roteiro | `Identificador do roteiro` / `Compressão do link` | `montarRoteiro`, `lerRoteiroCompacto` |
| retomar pelo link | `Retomar um roteiro a partir do link` | `retomarRoteiro` |
| tela do técnico | fim do arquivo | `desenharCampo` |

---

## 4. Estado global (o que existe e quem manda nele)

### 4.1 Estado de UM roteiro — trocado ao mudar de aba

```
stops[]          paradas escolhidas, NA ORDEM da viagem
originLatLng     [lat, lng] da origem
originMarker     o pino da origem no mapa
routeLine        a polyline traçada
stopMarkers[]    os marcadores numerados
ultimoResumo     { d: metros, t: segundos, g: trajeto simplificado (v8.16.0) }
idRoteiro        o rid, que o link leva
```

⚠️ **Essas sete são as do técnico ATIVO.** Elas são lidas em ~150 lugares (só
`stops` aparece 83 vezes), e foi por isso que as abas não viraram uma
refatoração: `salvarNoTecnico()` copia as sete para o objeto da aba e
`carregarDoTecnico()` traz as da outra. Nenhuma das ~150 chamadas mudou.

⚠️ **A exceção são as camadas do mapa**: `linha`, `marcadores` e `origemMarker`
de cada técnico ficam no mapa o tempo todo — é o que permite ver as rotas
juntas. `realcarCamadas()` só muda qual está acesa.

### 4.2 Estado que não troca de aba

```
clientPoints[]   todos os pontos da base + as avulsas (cada um com .marker)
gruposClientes[] a mesma base agrupada por camada, só para o checklist
tecnicos[]       as abas; tecnicoAtivo é o índice da aberta
arranjo          { local, ordem, pesos, fixas, janelas } — onde cada módulo está
                 (SEIS: m1 m2 m3 m4 m5 m7 — o m6 "Enviar para o campo" virou
                  parte do m5 na v8.18.0, e o apelido não foi reaproveitado)
map              o Leaflet
diaRotaEscolhido 'hoje' | 'proximo' — o dia da rota, o MESMO para todas as abas (v8.27.0)
```

### 4.3 Preferências no navegador

| Chave | O que guarda |
|---|---|
| `hg_tema` | claro / escuro |
| `hg_vidro` | vidro ligado |
| `hg_janelas` | janelas livres ligadas |
| `hg_ima` | ímã de alinhamento |
| `hg_leve` | **modo leve** |
| `hg_foco_rota` | o que o mapa mostra dos clientes: `0` tudo / `1` apagado / `2` escondido |
| `hg_campo_mapa` | a faixa de mapa da tela do campo (no aparelho de quem abriu o link) |
| `hg_base_clientes` | a última base `.umap` carregada |
| `hg_origem_padrao` | a origem que volta pronta |
| `hg_tipos_servico` | a lista de tipos |
| `hg_voltar_origem` | o interruptor de retorno |
| `hg_zoom_parada` | zoom ao clicar na parada |
| `hg_roteiro_aberto` | o módulo Roteiro aberto (ausente = fechado, que é o padrão) |
| `hg_colunas_minimizadas` | **só na beta (beta.26)**: lista das colunas minimizadas (`["painel","g1",…]`); ausente = todas à vista. Coluna que esvazia sai da lista. (A `hg_painel_oculto` da beta.25 é apagada ao abrir) |
| `hg_modulos_recolhidos` | **só na beta (beta.24)**: lista dos módulos fechados (`["m1","m2",…]`); ausente = todos abertos. O Roteiro segue com a chave dele |
| `hg_largura_painel`, `hg_largura_guia`, `hg_largura_guia2`…`hg_largura_guia5` | larguras (painel e as cinco colunas, v8.30.0) |
| `hg_alturas_modulos` | alturas do checklist e das paradas no painel |
| `hg_arranjo_modulos` | o arranjo guardado pela linha "Guardar esta organização" do menu Exibição (era o disquete até a v8.24.2) |
| `hg_dia_planejado` | o planejamento do dia (oferecido ao abrir) |
| `hg_pendencias` | as pendências, `{v:1, itens:[…]}`; entregues ficam 90 dias (v8.36.0) |
| `hg_trechos` | o "um trecho por vez" ligado (`1`); ausente = desligado, a rota aparece inteira (v8.31.0) |
| `hg_municipios` | o município de cada coordenada já consultada (`"lat,lng"` com 4 casas → nome), para os avisos de feriado (v8.27.0) |
| `hg_link_compativel` | formato do link (legível x comprimido) |
| `hg_prog_r_<rid>` | progresso do campo, por roteiro |
| `hg_prog_h_<rid>` | a hora de cada conclusão, `{chave: epoch ms}` (v8.33.1; `hg_prog_h_c_<codigo>` para link sem `rid`) |
| `hg_progresso_<codigo>` | idem, para link antigo sem `rid` (só leitura, convertido na 1ª abertura) |

---

## 5. Os atributos do `<html>` e o que cada um liga

O CSS inteiro dos modos pendura neles. Nenhum tem JS decidindo layout — quem
desenha é o CSS.

⚠️ Os **quatro primeiros** são aplicados pelo script do `<head>`, antes da
primeira pintura, porque mudam o layout e a tela saltaria. O **`data-foco`**
(v8.15.0) é de outra categoria: só existe depois que há marcadores no mapa, e é
escrito por `aplicarFocoNaRota()`.

| Atributo | Valores | Liga |
|---|---|---|
| `data-tema` | `escuro` / `claro` | a paleta inteira e o conjunto de ladrilhos |
| `data-vidro` | `1` / `0` | mapa em tela cheia + `backdrop-filter`, ou colunas em fila |
| `data-janelas` | `1` / `0` | colunas absolutas com puxador, ou fila |
| `data-leve` | `1` / `0` | **manda nos dois acima** e mata transições, animações e sombras |
| `data-foco` | `0` / `1` / `2` | quanto as bolinhas fora da viagem apagam: nada, `.18`, ou somem |

⚠️ **`data-leve` não apaga a escolha dos outros.** Ligado, ele força
`data-vidro=0` e `data-janelas=0` sem tocar no `localStorage`; ao sair,
`vidroGuardado()` e `janelasGuardado()` devolvem o que estava lá.

⚠️ **Regra permanente (24/09/2026):** toda alteração nova precisa funcionar com
`data-leve="1"`. Nada pode depender de `transitionend`, `animationend`, de uma
animação terminar, nem do mapa estar em tela cheia.

---

## 6. Os caminhos que cruzam o app inteiro

### 6.1 Da base à rota

```
arquivo .umap
  → lerUmap()          quebra em camadas (= clientes) e pontos (= filiais)
  → importClients()    monta clientPoints[] e gruposClientes[], põe no mapa,
                       salva a base, e chama oferecerRetomarDia()
  → renderChecklist()  desenha a cascata Grupo → Camada → Unidades
  → [checkbox]         entra/sai de stops[]
  → renderStopsList()  desenha a ordem da viagem (e agenda salvarDia)
  → routeBtn / optimizeBtn
  → drawResult()       polyline + marcadores numerados, na cor do técnico
  → prepararEnvio()    guarda ultimoResumo e revela #envioSection, que desde a
                       v8.18.0 mora DENTRO do módulo Rota (m5)
  → atualizarResumoDia()  soma os km de todas as abas
```

### 6.2 Do escritório ao campo

```
montarRoteiro()        monta o texto do formato v11 (12 grupos separados por ~;
                       o 11º é o trajeto, para o mapa da tela do campo; o 12º,
                       o dia da rota AAAAMMDD, v8.29.0)
  → comprime (gzip nativo) ou deixa legível, conforme hg_link_compativel
  → link "…/#z=" ou "…/#r="
  → [WhatsApp]
  → outra máquina abre: modoCampoAtivo = true
  → lerRoteiroCompacto()  entende v5 em diante — a versão é comparada como
                          NÚMERO desde a v8.33.1, então um formato mais novo
                          abre e só perde os grupos que não conhece (sem o 11º
                          grupo, o mapa fica só com os pontos; sem o 12º, não
                          há data nem aviso de dia)
  → desenharCampo()       cartão da vez, faixas das concluídas, linhas das outras
  → progresso em hg_prog_r_<rid>, por COORDENADA da parada
                          (e a hora de cada uma em hg_prog_h_<rid>, v8.33.1)
```

⚠️ **O link é a única coisa que sai da máquina, e ele viaja depois do `#`** —
o que vem depois do `#` não é enviado ao servidor. É o que sustenta a regra de
"nenhum dado de cliente em servidor".

### 6.3 Qualquer mexida que invalide a rota

```
mudou stops, origem, retorno, ou trocou a base
  → invalidarRota()    tira a linha e os marcadores DO TÉCNICO ATIVO,
                       zera ultimoResumo, esconde o link
  → atualizarResumoDia()
```

⚠️ `invalidarRota()` mexe só no técnico ativo — as rotas das outras abas ficam.

⚠️ **A origem só passou a invalidar a rota na v8.26.0.** Este mapa afirmava isso
desde a v8.8.0 e o código não fazia: `setOrigin()` não chamava `invalidarRota()`,
e digitar no campo de origem zerava a coordenada sem tocar na rota. Achado na
varredura de 10/10/2026.

⚠️ **Trocar a base (`importClients`) zera só a aba ABERTA.** As outras abas
ficam com paradas da base antiga. Em aberto, esperando decisão — ver a tabela
da varredura na `MEMORIA-DO-PROJETO.md`.

---

## 7. Armadilhas que já morderam (não repetir)

1. **Relógio de quadros parado.** Em aba que não está pintando, o navegador
   pausa `requestAnimationFrame` e as transições/animações. `moveend` pode não
   chegar, `setView` animado não aplica, `getComputedStyle` devolve o último
   valor confirmado. Toda animação do app tem rede de `setTimeout`.
   *Já mordeu nas v6.5, v6.9, v8.0.0, v8.1.0, v8.4.2, v8.7.0 e v8.17.0.*
   ⚠️ A da **v8.17.0** é a mais instrutiva: o clique na parada tinha o centro
   calculado certo, mas o `setView` **animado** era o único caminho até lá. Não
   basta a conta estar certa — o caminho até o resultado também não pode
   depender da animação.
2. **O arraste da parada usa `setPointerCapture`,** então `pointermove` e
   `pointerup` são escutados na **alça**, não na janela. Teste que dispara
   esses eventos em `window` vê o arraste COMEÇAR (a classe e o indicador são
   criados no `pointerdown`) e nunca terminar — parece um bug que não existe.
   *Descoberto testando a v8.22.1.*
3. **Largura da tela lida ao vivo em coisa que o "Guardar" compara** (o disquete, até a v8.24.2).
   `aplicarArranjo()` roda a cada `resize` e chama `atualizarBotaoArranjo()`,
   que compara a tela com `arranjoGuardado() || arranjoNormal()`. Se o "normal"
   depender da largura **atual**, arrastar a janela muda a referência e o
   "Guardar" acende sozinho (e o ponto âmbar do "Exibição" junto), sem ninguém ter mexido em nada. Por isso
   `abreEmDuasColunas` é decidido **uma vez, na abertura** (v8.19.0), como a
   geometria padrão das janelas livres já era desde a v8.4.0.
4. **`#map` nunca pode ser `position:static`.** Os painéis do Leaflet se ancoram
   no primeiro ancestral posicionado; static faz eles vazarem por cima do painel.
5. **`display:contents` não muda a árvore do HTML** — o seletor precisa descer
   pela `section`.
6. **Regra de elemento vence em silêncio.** `header{align-items:baseline}`
   chegou na tela do campo e zerou a barra de progresso por meses.
7. **`offsetTop` num elemento sticky já vem com o deslocamento embutido.**
8. **O id de um ponto da base é `c<camada>_<feature>`** — reordenar uma camada
   no uMap muda todos. Casar parada guardada é sempre por **coordenada**.
9. **Depois de um `await`, a tela não é mais a de antes.** A resposta do OSRM
   era aplicada ao que estivesse aberto quando chegasse: uma parada marcada
   durante o cálculo sumia, e trocar de aba fazia a lista de um técnico ir
   parar na aba de outro. Só aparece com a rede lenta — testar atrasando o
   `fetch`. *Mordeu até a v8.25.0.*
10. **`stops` é CÓPIA do ponto da base (v8.9.0).** Mudar um dado do ponto (o
    nome da avulsa) não chega à viagem sozinho, e o checklist — que lê a base —
    mostra o valor certo e esconde o defeito. *Mordeu da v8.9.0 à v8.25.0.*
11. **Valor em pixel escrito num path do Leaflet envelhece no primeiro zoom.**
    O `stroke-dasharray` do efeito de traçar ficava no path, e a metade da
    linha caía no vão ao aproximar. Tem de sair quando o efeito acaba.

---

## 8. O que NÃO está no arquivo

- Nenhuma dependência instalada. Leaflet vem do cdnjs; as fontes, do Google.
- Nenhum build, nenhum bundler, nenhum teste automatizado.
- Nenhum dado de cliente. A base real entra por upload e fica no navegador.
