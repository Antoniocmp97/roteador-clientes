# Roteador de Clientes — Hagamorfis

> Resumo do projeto, carregado em toda sessão e por todo agente — por isso
> CURTO. A memória completa (cada funcionalidade com os ⚠️, as medições, as
> lições, o histórico e a tabela de versões) está em **`MEMORIA-DO-PROJETO.md`**
> (~230 KB): **consulte por busca** (Grep pelo nome da função, da chave `hg_*`,
> da versão "v8.xx" ou da funcionalidade) e leia só a seção que importa —
> **nunca o arquivo inteiro**.
>
> **Última atualização:** 05/12/2026 — site **v8.37.0**; beta **8.38.0-beta.26**.

---

## 1. O que é

App web (um `index.html`, sem build) que lê os clientes de um backup do uMap
(`.umap`) e traça rotas de visita dentro do próprio app (Leaflet + OSRM),
manda o roteiro para o técnico por link (tela do campo, no celular) e organiza
o dia do escritório. Empresa em Criciúma/SC. Interface em português do Brasil.

- **Site:** https://antoniocmp97.github.io/roteador-clientes/ (`main` publica sozinho)
- **Beta:** `…/roteador-clientes/beta/` — `beta/index.html`, com as **regiões
  prontas** (ver §5). Memória separada (`hg_*` vira `hgbeta_*`), selo BETA,
  `noindex`. ⚠️ **Não levar nada da beta ao site sem o usuário liberar.**
- **Repositório PÚBLICO:** github.com/antoniocmp97/roteador-clientes

## 2. Regras de trabalho (valem sempre)

1. **Implementar e testar, mas perguntar antes de commit/push.** `.haga` do
   usuário = pode commitar e publicar agora (vale para o que está pronto
   naquele momento).
2. **Toda mudança funciona com o MODO LEVE ligado** (máquinas antigas de
   futuros clientes). Nada pode depender de `transitionend`/`animationend`, de
   uma animação terminar, nem do mapa em tela cheia. **Testar nos dois estados.**
3. **`.Verify`** = revisão completa do repositório inteiro e do que está no ar
   (código, `MAPA-DO-CODIGO.md`, documentação, `.gitignore`, versão publicada,
   funcionalidade nas duas telas e nos dois estados do modo leve). **Não
   autoriza publicar.** Detalhe em `MEMORIA-DO-PROJETO.md`, "Regras de
   trabalho vigentes".
4. **Dado real de cliente NUNCA no repositório** (público). Bases reais em
   `dados-reais/` (no `.gitignore`); testes com `notas/BASE-TESTE.umap`
   (fictícia) ou `Exemplos/exemplo.umap`. Backup novo só sobe depois de varrer
   os nomes reais e liberar a pasta no `.gitignore` (`!backups/<pasta>/`).
5. **Proposta visual nasce como página de comparação** (`COMPARACAO-*.html`,
   fora do repo): o usuário assimila melhor por imagem. Efeito curto se
   compara em sequência e no mesmo lugar.
6. **Agentes (`.claude/agents/`): `testador` (modelo sonnet) e `usabilidade`.**
   Só leem e reportam. São caros (200–340 mil tokens por rodada cada): rodar
   **nos marcos** (ex.: antes de levar a beta ao site), **um de cada vez**, e
   fazer os testes dos ajustes pequenos na própria sessão.
   ⚠️ **Lembrete pedido pelo usuário (01/12/2026): ao fim de cada mudança,
   SUGERIR a forma de teste mais eficaz para o tamanho dela** — e dizer o
   porquê em uma linha:
   · **ajuste pequeno** (texto, cor, um botão, uma correção pontual): teste
     direto na sessão, pelo modelo atual — barato e suficiente;
   · **funcionalidade nova ou mudança de fluxo**: sessão + `testador` (sonnet)
     para regressão nos dois estados do modo leve e nas três larguras;
   · **marco** (beta indo para o site, mudança estrutural, antes do `.haga` de
     uma leva grande): `testador` e depois `usabilidade`, um de cada vez.
7. Ao fechar versão: constante `VERSAO`, `LOG-ALTERACOES.txt`, backup em
   `backups/vX.Y.Z_AAAA-MM-DD_apelido/` (index + LEIA-ME), linha na tabela de
   versões da `MEMORIA-DO-PROJETO.md` e, se mudou regra/estado, este arquivo.

## 3. Lições que pegam em qualquer mudança

- **Seção chamada na CARGA usa `var` e função**, nunca `const`/`let` de topo:
  `renderStopsList()`/`renderAbas()` rodam antes de a seção ser lida, e a zona
  morta derruba o app.
- **Depois de um `await`, a tela não é mais a de antes**: conferir se o pedido
  ainda vale (`retratoDoPedido()`/`pedidoMudou()`).
- **`stops` guarda CÓPIA** do ponto da base (v8.9.0): comparar por `id`, nunca
  por identidade; mudar dado do ponto exige mudar as cópias de todas as abas.
- **A animação nunca é o único caminho até o resultado**: rede de
  `setTimeout` (aba sem pintura não termina animação nem dispara `moveend`).
- **`[hidden]` perde para `display` do CSS** — há a regra global
  `[hidden]{display:none !important}`. Regra de elemento (`header{}`) alcança
  qualquer bloco com aquela tag.
- **`#map` nunca `position:static`** (painéis do Leaflet pintam por cima).
- Estilo inline num elemento do Leaflet sobrevive ao zoom; geometria em pixel
  não. Tolerância de tela se mede em pixel, não em graus.
- **Testar no navegador do Claude:** subir com `preview_start {name:
  "hagamorfis-static"}`; redimensionar a emulação NÃO dispara `resize`
  (`window.dispatchEvent(new Event('resize'))`); aba sem pintura deixa
  transição no meio (`document.getAnimations().forEach(a => a.finish())`);
  sem permissão de localização (não mexer no 📍 sem testar na máquina real).
- **Afirmação de documento se confere rodando**, não lendo.

## 4. Estrutura técnica (resumo)

- **Stack:** Leaflet 1.9.4 (cdnjs) · ladrilhos Esri Dark/Light Gray (filtro CSS
  no escuro) · OSRM público (rota e otimização) · Nominatim (endereço e
  município, 1 req/s) · fontes Inter (palavra) e JetBrains Mono (número).
- **Identidade:** tema escuro padrão, toda cor é variável CSS (`--amber`
  origem/rota/ação, `--teal` cliente/sucesso, `--danger`); escala de texto
  10,5 · 11,5 · 13 px; botão com nome sempre que der (v8.25.0); ícones em
  traço SVG. Ponto 2 da revisão de layout (âmbar demais, 3,1:1 no tema claro)
  **em aberto por escolha do usuário**.
- **Onde cada coisa mora no `index.html`:** `MAPA-DO-CODIGO.md`.
- **Link do roteiro:** fragmento `#z=`/`#r=`, formato v11 (dia da rota no 12º
  grupo); o leitor aceita formatos futuros. Progresso do campo por roteiro
  (`hg_prog_r_<rid>`) e hora de cada conclusão (`hg_prog_h_<rid>`).
- **O que fica no navegador** (chaves `hg_*`): base, origem padrão, tipos,
  preferências de exibição, arranjo, municípios, pendências (90 dias de
  histórico), planejamento do dia (restaurado só se a pessoa aceitar).

## 5. Estado e frentes abertas

- **Site (v8.37.0):** roteiro por técnico em abas, otimização com ★
  prioritárias, retorno à origem, tela do campo com mapa e trecho da vez,
  feriados por município, pendências (gaveta com lançamento, agrupamento por
  proximidade, envio para técnico, baixa), módulos móveis em até 6 colunas,
  vidro/modo leve/janelas soltas. Detalhe de cada uma na memória (§2 de lá).
- **Beta (8.38.0-beta.26) — regiões prontas + área desenhada à mão (✎) + recolher módulos e gaveta** (`REQUISITOS-REGIOES.md`,
  decisões D1–D19): lista por cidade, cidade pronta por X entregas ou N dias
  úteis, "vai junto", adiar, Montar rota/Dividir, perímetro da cidade e
  "Todas as áreas", gaveta com vidro e móvel (puxador), ordem à mão e mover de
  cidade pela alça, vão de encaixe, encaixar entrega na rota (botão ou arraste
  até a Ordem da viagem), menu "⋯", Desfazer em pilha (baixa, exclusão,
  encaixe, mudança de cidade, Mandar, Adiar), chevron em todo módulo, gaveta
  recolhida numa lingueta e minimizar cada coluna (faixa "—" no topo) ou todas (menu Exibição) (beta.26) (beta.24, ponto 1C da `COMPARACAO-PAINEIS-E-PENDENCIAS.html`;
  os pontos **2 — redimensionar conforme o monitor** e **3 — polir a gaveta**
  da mesma página ainda esperam a escolha dele). ⚠️ O usuário quer, no futuro,
  **alargar a gaveta** ("deixar mais fluido") e **alças para ajustar as formas** da área desenhada (opção C da COMPARACAO-FERRAMENTAS-AREA.html, adiada em 01/12/2026). Para levar ao site: diff
  `index.html` × `beta/index.html` tirando o desvio `hgbeta_`, o selo, o
  `noindex` e o título "BETA".
- **Servidor (Fase B, Cloudflare Workers + D1):** escolhido em 25/10/2026,
  planejado em `PLANO-SERVIDOR.md` e `PLANO-METRICAS.md`. Pendentes: conta
  Cloudflare do usuário, Node.js nesta máquina, aceite da revisão do ADR-01.
- **Outras em aberto:** trocar o OSRM público; decidir sobre o arquivo único;
  achados pendentes das revisões (varredura de bugs A–D, usabilidade 3–7,
  ajustes da usabilidade da beta) — listas na memória, §8.

## 6. Pastas

```
index.html · beta/index.html · CLAUDE.md (este) · MEMORIA-DO-PROJETO.md
MAPA-DO-CODIGO.md · LOG-ALTERACOES.txt · README.md · .gitignore
PLANO-METRICAS.md · PLANO-SERVIDOR.md · REQUISITOS-REGIOES.md
FERIADOS-2026.md (conferir a tabela DATAS_FIXAS todo ano) · Feriados_Municipais_Ano_2026.pdf
Exemplos/ (exemplo.umap fictício, ícones Waze/Maps) · .claude/ (launch.json, agents/)
— só na máquina (.gitignore): backups/ · dados-reais/ · notas/ · MISCELANEA/
  TUTORIAL/ · ARQUITETURA-E-REQUISITOS.html · COMPARACAO-*.html · *.zip
```

## 7. Versionamento

`MAIOR.MENOR.AJUSTE`: ajuste leve (texto, cor, documentação) sobe o terceiro;
mudança de comportamento sobe o do meio e zera o terceiro. O número aparece
no selo das duas telas (constante `VERSAO`). Beta usa `8.38.0-beta.N`.
Antes de mudança estrutural: **marco** = tag anotada + pasta
`backups/MARCO_…` com todos os arquivos versionados. Backup completo para
outra máquina: `backups/PROJETO-COMPLETO_*.zip` (tem dado real — não enviar).
