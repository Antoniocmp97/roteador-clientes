# Requisitos — Regiões prontas (mapeamento automático por município)

> Escrito em 29/11/2026, a partir da conversa do mesmo dia.
> **Status: implementado na página BETA (`beta/index.html`), fora do site.** As quatro decisões de
> base (29/11) e as seis respostas da primeira rodada de perguntas (29/11) já
> estão na seção 3. Sobram as perguntas novas da seção 12, e a interface espera
> uma comparação visual (seção 14).
>
> É a continuação natural das **Pendências (v8.36.0)**: lá o escritório agrupa
> à mão quando decide olhar; aqui o app **avisa sozinho** quando uma cidade
> juntou entregas suficientes para valer a viagem.

---

## 0. De onde isto veio

Pedido do usuário:

> *"Vamos elaborar a engenharia de requisitos para a ideia de mapeamento
> automático por região, após quantidade X de entregas. Acredito que possa ser
> um diferencial muito forte."*

O contexto é o mesmo das pendências: a empresa recebe pedido de toner o tempo
todo e às vezes **segura entregas para juntar**. Hoje quem decide "já dá para ir
a Içara" é a memória de alguém do escritório. O app já tem tudo para fazer essa
conta sozinho — a lista de pendências com a data de cada uma, o município de
cada coordenada e o agrupamento por proximidade.

---

## 1. O problema e o objetivo

**Problema.** Segurar entregas economiza viagem, mas depende de alguém lembrar.
Dois erros acontecem nos dois sentidos:
- **sair cedo demais** — uma viagem a outra cidade para 1 ou 2 entregas;
- **esquecer** — um cliente isolado espera dias porque "ainda não juntou".

**Objetivo.** Quando um município acumula **X entregas livres**, ou quando a
entrega mais antiga dele espera **N dias**, o app mostra um aviso com a **rota
já montada** daquela cidade — quantas entregas, km estimado, dias de espera — e
o escritório manda para um técnico com um clique.

**Por que é diferencial.** Roteirizador comum responde "qual a melhor ordem
para as paradas que eu escolhi". Este responde a pergunta anterior: **"quando
vale a pena ir, e para onde"**. É a diferença entre ferramenta e assistente.

---

## 2. Partes interessadas

| Quem | O que espera | O que não pode acontecer |
|---|---|---|
| **Escritório** (planeja) | Saber sem fazer conta quais cidades "estão prontas" | Perder o controle do dia: nada entra na rota sem ele mandar |
| **Técnico** (executa) | Rotas mais cheias e menos idas e voltas | Receber rota que muda sozinha depois de sair |
| **Cliente final** (recebe o toner) | Não ficar esquecido | Esperar mais porque "a cidade dele nunca enche" |
| **Futuro cliente do app** | Funcionar em computador antigo, sem configurar nada | Precisar desenhar região ou contratar serviço antes de usar |

---

## 3. Decisões já tomadas (29/11/2026, pelo usuário)

| # | Pergunta | Decisão | Consequência |
|---|---|---|---|
| D1 | O que é "região"? | **Município** | Reaproveita `hg_municipios` e a fila do Nominatim (1,1s entre consultas). É como a equipe fala. ⚠️ Criciúma sozinha pode passar do que um técnico faz num dia — tratado em RN-06 |
| D2 | O que o app faz ao atingir o gatilho? | **Avisar e sugerir** | Nada entra na viagem de ninguém sem clique. O aviso traz a rota montada; mandar reaproveita `pendMandar()` |
| D3 | O que dispara? | **Quantidade X OU espera de N dias** | A espera é a rede de segurança do cliente isolado |
| D4 | Onde o aviso aparece? | **No app, por enquanto** | Sem servidor. O aviso é calculado quando o app está aberto. Com a Fase B (servidor Cloudflare) vira aviso com o app fechado — ver seção 11 |
| D5 | X = 5 e N = 5 servem para começar? | **Sim** | Valores iniciais de RN-08 |
| D6 | Criciúma, a cidade-base, entra? | **Entra, como região normal** | Sem exceção no código. Por ser grande, é a que mais vai precisar de "Dividir" (RN-06) |
| D7 | Espera em dias corridos ou úteis? | **Dias úteis** | RN-02 muda: sábado, domingo e feriado não contam. Reaproveita a tabela de feriados da v8.27.0 |
| D8 | Quantas paradas por dia (teto)? | **Variável**: de 2 entregas em 5 paradas até 13 entregas em 15 paradas, porque as entregas são **mescladas com atendimentos** | Não existe teto fixo. A divisão automática por teto sai; vira um "Dividir em N rotas" manual (RN-06), e o aviso mostra o que o técnico **já tem** na viagem antes de mandar |
| D9 | Cidades pequenas no caminho entram junto? | **Algumas sim, outras não — configurável** | Conceito novo: **cidade que vai junto** (RN-09, RF-14) |
| D10 | Que tipo de serviço dispara? | **Ambos** (entrega e manutenção) | O tipo não filtra nada; todas as pendências livres contam |
| D11 | O quadradinho do mapa também conta dias úteis? | **Sim** | `pendDias()` passa a contar dias úteis, e com ela as cores (0–2 · 3–5 · 6+) e o texto da gaveta. Muda a v8.36.0: uma entrega da sexta deixa de aparecer âmbar na segunda |
| D12 | A regra do "vai junto" (C9) está certa? | **Sim** | RN-09 como escrita |
| D14 | Onde as regiões aparecem na gaveta? (comparação, aba 1) | **C2 · Lista por cidade**: a lista "Todas" passa a ser agrupada por município, cada cidade é um cabeçalho, e as prontas vêm primeiro, acesas, com "Montar rota" no cabeçalho. "Montar rotas à mão" fica dobrado. **Com o "Desfazer" em rodapé fixo** (B, pré-requisito de todas) | Perde a ordem geral "da mais antiga"; dentro de cada cidade, a mais antiga primeiro |
| D15 | Cores dos grupos no mapa (aba 2) | **A · Grupo tracejado, sem âmbar**: grupo = contorno tracejado afastado, paleta sem âmbar/laranja/vermelho; técnico = anel contínuo na cor dele | O azul também é cor de técnico — a diferença fica no traço |
| D16 | "Dividir em [N] rotas" (aba 3) | **Aprovado**: frase única + "com quantidade parecida"; some o "no máximo N"; grupos com nome das cidades | — |
| D17 | Legenda das idades (aba 4) | **Aprovada**: linha acima da lista, "em dias úteis" | — |
| D18 | Configuração do "vai junto" (aba 5) | **Aprovada** — ⚠️ a aba tinha duas formas (A lista de cidades, B cartão por cidade principal); qual delas, confirmar antes de implementar | — |
| D19 | Onde implementar | **Fora do site original** (pedido de 29/11/2026: "deixe os implementos apenas fora do site original, não implemente nada lá ainda"). O `index.html` publicado não recebe nada das regiões prontas até ele liberar | — |
| D13 | Quais cidades começam como "vai junto"? | Exemplo dele: **Turvo vai junto com Araranguá**. O resto ele configura à mão, "pois existem outras variáveis" | A configuração **nasce vazia** — nada vem pré-preenchido, nem o exemplo. A tela de configuração precisa ser fácil o bastante para ele mesmo montar |

---

## 4. Glossário

- **Pendência livre** — entrega lançada, não entregue e que **não está na viagem
  de nenhum técnico** (`pendLivres()`, já existe). Só as livres contam.
- **Região** — o município da coordenada da pendência.
- **Limiar X** — quantas pendências livres numa região disparam o aviso.
- **Espera N** — quantos dias a pendência livre mais antiga de uma região pode
  esperar antes de disparar o aviso, mesmo abaixo de X.
- **Região pronta** — região que atingiu X ou N. É o que gera o aviso.
- **Adiar** — o escritório viu o aviso e decidiu não ir agora; o aviso some até
  a data escolhida ou até a região ganhar uma pendência nova.
- **Cidade que vai junto** — município pequeno configurado para **acompanhar**
  outro (ex.: Morro da Fumaça vai junto com Içara). As pendências dele não
  disparam aviso pela quantidade; são oferecidas dentro do aviso da cidade
  principal quando ela fica pronta.

---

## 5. Escopo

**Dentro (fase 1, sem servidor):**
- descobrir o município de cada pendência;
- calcular as regiões prontas sempre que a lista de pendências ou a viagem mudar;
- mostrar as regiões prontas com rota estimada;
- mandar uma região pronta para a viagem de um técnico (existente ou novo);
- adiar um aviso;
- configurar X e N (padrão para todas, e exceção por município);
- configurar quais cidades pequenas "vão junto" com qual cidade principal;
- dividir uma região em 2 ou 3 rotas, a pedido.

**Fora (por enquanto):**
- aviso com o app fechado (WhatsApp, e-mail, notificação) — depende do servidor;
- atribuir técnico sozinho (rejeitado em D2);
- regiões desenhadas no mapa, bairros, ou grupos do uMap (rejeitados em D1);
- previsão de demanda (seção 11, fase 3);
- janela de horário do cliente e duração da visita (limitação já registrada no
  `CLAUDE.md`, seção 7).

---

## 6. Cenários (histórias com critério de aceite)

**C1 — A cidade enche.**
Dado X = 5 para todas as cidades, e Içara com 4 pendências livres,
quando o escritório lança a 5ª pendência em Içara,
então a aba "Pendências" passa a sinalizar uma região pronta, e a gaveta mostra
"Içara · 5 entregas · ~34 km · a mais antiga espera 3 dias" com o botão
"Montar rota".

**C2 — O cliente isolado.**
Dado N = 5 dias, e Forquilhinha com 1 pendência livre lançada há 5 dias,
quando o app é aberto,
então Forquilhinha aparece como região pronta **pela espera**, e o aviso diz
isso ("1 entrega esperando 5 dias"), e não "cheia".

**C3 — Mandar para um técnico.**
Dada a região pronta Içara,
quando o escritório aperta "Montar rota" e escolhe "Técnico 2",
então as 5 entram na viagem do Técnico 2 (mesma mecânica do "Mandar para a
rota" de hoje), a aba troca para ele, o status diz "agora é só traçar", e Içara
**deixa de ser região pronta** (as pendências não estão mais livres).

**C4 — Desfazer sem querer.**
Dado C3 concluído,
quando o escritório remove essas paradas da viagem do Técnico 2,
então as pendências voltam a ser livres e Içara volta a ser região pronta,
**sem nenhum código novo** — porque "na rota de" é calculado (`pendDono`).

**C5 — Adiar.**
Dada a região pronta Içara,
quando o escritório escolhe "Adiar até amanhã",
então o aviso de Içara some até amanhã, **a não ser que** uma pendência nova
seja lançada em Içara antes disso.

**C6 — Cidade grande demais.**
Dado Criciúma com 17 pendências livres,
quando Criciúma vira região pronta,
então o aviso mostra as 17 numa rota só e oferece **"Dividir em 2 / 3 rotas"**;
escolhido o número, a divisão é por proximidade equilibrada (a mesma de
`pendSugerir`), cada rota com seu km e seu botão de mandar. ⚠️ Não há divisão
automática: o teto depende de quantos atendimentos o técnico tem no dia (D8).

**C6b — O técnico já tem atendimentos.**
Dado o Técnico 2 com 6 paradas na viagem,
quando o escritório abre "Montar rota" da região Içara (5 entregas),
então a escolha do técnico mostra "Técnico 2 · já tem 6 paradas → ficaria com
11", para a decisão ser tomada vendo o total.

**C9 — Cidade que vai junto.**
Dado Morro da Fumaça configurado para ir junto com Içara, com 2 pendências,
e Içara ficando pronta com 5,
então o aviso de Içara diz "5 entregas · + 2 em Morro da Fumaça (vai junto)",
com as duas já marcadas e podendo ser desmarcadas antes de mandar.
E se as 2 de Morro da Fumaça esperarem N dias úteis sem Içara ficar pronta,
então Morro da Fumaça dispara **sozinha, pela espera** (ninguém fica esquecido
por estar pendurado em outra cidade).

**C7 — Município ainda desconhecido.**
Dada uma pendência recém-lançada cujo município o Nominatim ainda não devolveu,
então ela aparece numa linha "Cidade ainda não identificada" que **só dispara
pela espera**, e passa para a região certa assim que o município chega, sem
recarregar.

**C8 — Feriado na cidade.**
Dado um feriado municipal em Içara no dia escolhido em "Rota para",
quando Içara é região pronta,
então o aviso mostra "Feriado em Içara" em vermelho (reaproveitando a tabela de
feriados da v8.27.0) — **avisa, não bloqueia**, como o resto do app.

---

## 7. Requisitos funcionais

| Id | Requisito | Prioridade |
|---|---|---|
| RF-01 | Ao lançar uma pendência, o app pede o município da coordenada pela fila já existente (`municipioDaParada`), se ainda não souber | Essencial |
| RF-02 | O app agrupa as pendências **livres** por município e calcula, para cada um: quantidade, dias da mais antiga e km estimado (`pendKm`, saindo da origem e voltando) | Essencial |
| RF-03 | Uma região é **pronta** quando quantidade ≥ X **ou** espera da mais antiga ≥ N | Essencial |
| RF-04 | O cálculo é refeito sempre que a lista de pendências ou qualquer viagem muda (gancho: `pendAtualizar`, que já é chamado por `renderStopsList`) e quando o município de uma pendência chega | Essencial |
| RF-05 | A aba "Pendências" sinaliza que existe ao menos uma região pronta, sem precisar abrir a gaveta | Essencial |
| RF-06 | A gaveta mostra as regiões prontas **antes** da lista comum, da mais urgente para a menos (ver RN-04), cada uma com o motivo ("5 entregas" ou "espera 6 dias") | Essencial |
| RF-07 | Cada região pronta tem "Montar rota" → escolher técnico (existente ou novo) → entra na viagem, pela mesma função de hoje (`pendMandar`) | Essencial |
| RF-08 | "Dividir em 2 / 3 rotas" no aviso de uma região (RN-06) | Importante |
| RF-08b | Na escolha do técnico, mostrar quantas paradas ele já tem e com quantas ficaria (C6b) | Importante |
| RF-14 | Configurar, por município, "**região própria**" (padrão) ou "**vai junto com** [cidade]"; as pendências da cidade que vai junto entram marcadas no aviso da principal (C9) | Importante |
| RF-09 | "Adiar" com opções "até amanhã" e "até a próxima segunda" | Importante |
| RF-10 | Configuração de X e N: um padrão para todas as cidades e exceções por município, num painel dobrável da gaveta | Importante |
| RF-11 | Ver a região pronta no mapa (enquadra as pendências daquela cidade e destaca os quadradinhos dela) | Importante |
| RF-12 | Feriado municipal do dia da rota aparece no aviso da região | Desejável |
| RF-13 | Pendências sem município conhecido ficam numa linha própria, que dispara só pela espera | Essencial |

---

## 8. Regras de negócio

- **RN-01 — Só conta pendência livre.** Pendência já na viagem de algum técnico
  não soma para a região.
- **RN-02 — Espera em dias úteis** (D7): sábado, domingo e feriado nacional não
  contam; o feriado **municipal da cidade da pendência** também não (tabela
  `DATAS_FIXAS`, v8.27.0). Pendência lançada na sexta e olhada na segunda
  espera 1 dia útil, não 3. ⚠️ Hoje `pendDias()` e as cores do quadradinho
  (0–2 · 3–5 · 6+) contam dias corridos; passam a contar dias úteis também
  (D11), para a entrega ter um número de espera só.
- **RN-03 — Adiar cai** quando a região ganha uma pendência nova ou quando a
  data do adiamento passa.
- **RN-04 — Ordem dos avisos:** primeiro as que dispararam **pela espera**
  (alguém está sendo esquecido), depois pela quantidade; em cada grupo, a de
  maior espera primeiro.
- **RN-05 — O aviso nunca mexe na viagem.** Só o clique em "Montar rota" muda
  `stops` (D2).
- **RN-06 — Sem teto fixo; divisão é escolha.** O dia do técnico vai de 5 a 15
  paradas porque mistura entregas com atendimentos (D8). O app não divide
  sozinho: oferece "Dividir em 2 / 3 rotas" e mostra o total que o técnico
  ficaria (RF-08b). A divisão usa a mesma rotina equilibrada de `pendSugerir`.
- **RN-07 — Exceção por município vence o padrão.** Município sem exceção usa X
  e N padrão.
- **RN-08 — Valores iniciais:** X = 5, N = 5 dias úteis (D5). ⚠️ Ajustar com o
  histórico (seção 10).
- **RN-09 — Cidade que vai junto** (D9): não dispara pela quantidade; entra
  marcada no aviso da cidade principal; dispara sozinha **só pela espera**. Uma
  cidade só pode ir junto com uma região própria (sem cadeia: A junto com B
  junto com C).
- **RN-10 — Todo tipo de serviço conta** (D10).

---

## 9. Requisitos não funcionais

| Id | Requisito |
|---|---|
| RNF-01 | **Modo leve** (regra 2 do projeto): nenhum aviso pode depender de animação terminar; sinalização por cor e texto, sem pulsar |
| RNF-02 | **Nominatim**: no máximo 1 consulta por segundo, pela fila que já existe; município consultado uma vez e guardado para sempre em `hg_municipios` |
| RNF-03 | **Sem servidor e sem dado saindo da máquina**, além da consulta de município por coordenada que o app já faz (ADR-01 intacto nesta fase) |
| RNF-04 | **Formato pronto para o servidor**: a configuração vai numa chave própria versionada (`hg_regioes`, `{v:1, ...}`); a pendência pode ganhar o campo opcional `mun`, sem mudar o `v:1` de `hg_pendencias` |
| RNF-05 | **Botões com nome** (lição da v8.25.0): "Montar rota", "Adiar", não ícone sozinho |
| RNF-06 | **Custo**: o cálculo é agrupar algumas dezenas de itens; precisa ficar abaixo de ~5 ms para poder rodar a cada `renderStopsList` |
| RNF-07 | **Tela estreita** (≤760px): a gaveta vira faixa inferior (como hoje) e as regiões prontas continuam no topo dela |
| RNF-08 | **Testável** pelo agente `testador` com a base fictícia e pendências criadas com `criada` no passado |

---

## 10. Como saber se funcionou (métricas)

O histórico já existe: `hg_pendencias` guarda `criada` e `entregue` de cada
entrega por **90 dias**. Antes de ligar o aviso, isso dá a **linha de base**.

| Métrica | Conta | O que se espera |
|---|---|---|
| Espera média | `entregue − criada`, média por semana | não subir (o aviso por N segura) |
| Espera máxima | maior `entregue − criada` da semana | **cair** — é o cliente isolado |
| Entregas por viagem a outra cidade | pendências entregues ÷ viagens com parada fora de Criciúma | **subir** |
| Avisos aceitos | "Montar rota" ÷ avisos mostrados | se muito baixo, X/N estão errados |

⚠️ Sem o servidor, "viagem" só é conhecida pela baixa à mão. A medição boa vem
com a Fase B.

---

## 11. Fases

1. **Fase 1 — no app (este documento).** Tudo acima.
2. **Fase 2 — com o servidor (Fase B do `PLANO-SERVIDOR.md`).** Pendências
   compartilhadas entre máquinas; o servidor calcula as regiões prontas de hora
   em hora e avisa com o app fechado; a baixa vem do "Marcar como concluída" do
   campo, e as métricas da seção 10 passam a ser automáticas.
3. **Fase 3 — o diferencial maior (ideia, não escopo).** Com alguns meses de
   histórico, o app sabe que um cliente pede toner a cada ~N dias. Ele passa a
   sugerir **pendências previstas** ("Escola X deve pedir esta semana") e a
   incluí-las na rota da cidade quando ela já vai sair. É entrega **antes** do
   pedido — o que nenhum roteirizador comum faz.

---

## 12. Perguntas em aberto (para o usuário)

P1 a P6 respondidas em 29/11/2026 (viraram D5–D10, seção 3); P7 a P9 também,
no mesmo dia (D11–D13). **Nenhuma pergunta de regra em aberto.**

---

## 13. Riscos

- **Município errado ou vazio no Nominatim** (ponto em zona rural, distrito com
  nome próprio): a pendência cai na região errada. Mitigação: RF-13 e mostrar o
  município na linha da pendência, para o escritório perceber.
- **Aviso que ninguém lê vira ruído** — se X e N estiverem baixos, toda cidade
  fica "pronta" sempre. Mitigação: métrica "avisos aceitos" e exceção por cidade.
- **Duas máquinas, duas listas** até o servidor existir: o aviso de uma não sabe
  das pendências da outra. Já é a limitação das pendências de hoje.

---

## 14. Próximo passo combinado

1. ✅ Todas as perguntas de regra respondidas (29/11, D5–D13).
1b. ✅ Comparação escolhida (29/11, D14–D18).
2. ⏳ O agente **`usabilidade`** está revisando a gaveta de Pendências (29/11):
   o que ele achar pesa em onde as regiões prontas vão caber.
3. ✅ Montada a **`COMPARACAO-REGIOES.html`** (fora do repositório) com duas ou três
   formas de mostrar as regiões prontas na gaveta e na aba, e a configuração de
   "vai junto" — o usuário assimila melhor por imagem.
4. ✅ Implementado **fora do site original** (D19) em `beta/index.html` (`8.38.0-beta.1`, 29/11); testador: 31 ok, 11 falhas corrigidas e retestadas.
5. O usuário testa a beta. Quando liberar, levar para o `index.html` tirando o desvio `hgbeta_`, o selo e o `noindex`.
