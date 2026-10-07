# Paleta de cores --- Zion Group

Extraída do site implementado (`src/styles/index.css` e componentes).
Serve para reproduzir o mesmo padrão em outro projeto.

A direção de identidade (corporativo, tecnológico, premium; verde
pontual) está em `.cursor/06_IDENTIDADE_VISUAL.md`. Este arquivo lista
os valores que a interface realmente usa.

------------------------------------------------------------------------

## Como o padrão funciona

O site alterna blocos **pretos** e **brancos**. O verde não pinta fundos
grandes: ele marca destaque, ícone, borda, glow e o botão principal.

Há três verdes, cada um com um papel. Misturá-los quebra o padrão.

  -----------------------------------------------------------------------
  Papel                   Hex                     Onde aparece
  ----------------------- ----------------------- -----------------------
  Destaque de conteúdo    `#7CCF12`               Rótulos, palavra do
                                                  hero, ícones, hub,
                                                  timeline, anéis, glow

  Navegação e marca       `#C6E824`               Link ativo, hover do
                                                  menu, início do degradê
                                                  do logo

  Ação (botão)            `#1E8A3A`               CTA principal. Hover
                                                  `#219440`
  -----------------------------------------------------------------------

Texto em fundo escuro é branco. Texto em fundo claro é quase preto
(`#0A0A0A`), com corpo em zinco. Rótulos de seção em fundo claro usam
esmeralda, não o lima.

------------------------------------------------------------------------

## Tokens (copiar)

``` css
:root {
  /* Fundos */
  --color-bg: #000000;          /* página, header, footer, seções escuras */
  --color-surface: #0b0b0b;     /* card, toast, modal */
  --color-raised: #121212;      /* campo de formulário */
  --color-paper: #f4f4f5;       /* seção clara alternativa */
  --color-ink: #0a0a0a;         /* texto em fundo claro */

  /* Linha e texto secundário */
  --color-line: #222222;        /* borda de card e campo */
  --color-muted: #9ca3af;       /* texto secundário no escuro */

  /* Verdes */
  --color-accent: #7ccf12;      /* destaque de conteúdo */
  --color-accent-ink: #062400;  /* texto sobre o verde, quando houver */
  --color-accent-strong: #1e8a3a; /* botão primário */
  --color-nav: #c6e824;         /* navegação ativa e marca */

  /* Feedback */
  --color-danger: #ef5350;
  --color-warning: #f9a825;

  /* Texto padrão da página */
  --color-text: #ffffff;
}
```

O token `--color-nav` não existe no código atual: o menu usa `#C6E824`
direto. Incluí aqui para o outro site não precisar caçar o valor.

Canais usados em sombra e borda (RGB separado, para opacidade):

``` css
--green-accent: 124 207 18;     /* #7CCF12 */
--green-nav: 198 232 36;        /* #C6E824 — usar como referência canônica também nos glows */
--green-cta: 30 138 58;         /* #1E8A3A */
--green-cta-deep: 24 116 50;    /* #187432 */
```

Uso: `rgb(var(--green-accent) / 0.2)`.

------------------------------------------------------------------------

## Verdes

### Destaque --- `#7CCF12`

RGB `124 207 18`. É o verde que se vê no conteúdo.

  Uso                               Valor
  --------------------------------- -------------------------------------------
  Texto e ícone                     `#7CCF12` sólido
  Glow de texto (hero)              `rgb(124 207 18 / 38%)`, blur \~22px
  Borda de card escuro em repouso   20%
  Borda de card escuro no hover     52%
  Fundo de ícone                    10% a 14%
  Anel interno do ícone             24%
  Borda do banner de conversão      25%, pulsa até 62%
  Hub: borda do card                `#7CCF12` sólido, fundo do card `#0C1610`
  Hub: raio                         traço a 55%, pulso `#D6FF6A`
  Timeline: ponto                   `#7CCF12`, borda `rgb(210 255 130 / 80%)`
  Timeline no pico                  borda `#F4FFC4`

Derivados claros, só em glow e pulso (não usar como texto):

  Hex         RGB             Papel
  ----------- --------------- ----------------------------
  `#D6FF6A`   `214 255 106`   Traço do pulso no hub
  `#D2FF82`   `210 255 130`   Borda do ponto da timeline
  `#F4FFC4`   `244 255 196`   Pico do ponto da timeline

### Navegação e marca --- `#C6E824`

RGB canônico: `198 232 36`.

O código legado possui alguns glows com `198 229 36` (`#C6E524`) e
`198 229 34`. Essas pequenas variações devem ser tratadas como
**inconsistências históricas de implementação**, não como novas cores da
marca.

Para novos componentes, usar sempre `#C6E824` / `198 232 36` como fonte
e variar apenas o alpha.

  ----------------------------------------------------------------------------------
  Uso                                 Valor
  ----------------------------------- ----------------------------------------------
  Link ativo e hover do dropdown      `#C6E824`

  Fundo do item no hover              `rgb(198 232 36 / 12%)`

  Anel interno do item                18% (desktop) / 28% (mobile)

  Traço sob o link ativo              `#C6E824` +
                                      `box-shadow: 0 0 10px rgb(198 232 36 / 55%)`

  Menu aberto (borda do burger)       `rgb(198 232 36 / 45%)`
  ----------------------------------------------------------------------------------

Degradê da palavra "Group" no logo, de cima para baixo:

``` css
linear-gradient(180deg, #c6e824 0%, #6fd80f 36%, #3d9a08 72%, #1b8500 100%);
```

  Parada   Hex
  -------- -----------
  0%       `#C6E824`
  36%      `#6FD80F`
  72%      `#3D9A08`
  100%     `#1B8500`

A palavra "Zion" no header e no footer é `#F4F4F5`. Em fundo claro,
"Zion" seria `#1A1A1B`.

### Ação --- `#1E8A3A`

RGB `30 138 58`. Verde mais fechado, só em botão.

  ------------------------------------------------------------------------------------
  Estado                  Fundo e borda           Sombra
  ----------------------- ----------------------- ------------------------------------
  Repouso                 `#1E8A3A`               `0 10px 28px rgb(30 138 58 / 38%)`

  Hover do CTA            `#219440`               mesma família, 48%, mais um glow
                                                  `rgb(124 207 18 / 18%)`

  Hover do botão de       `#187432`               ---
  formulário                                      

  Desabilitado            fundo `#222222`, texto  ---
                          `#9CA3AF`               
  ------------------------------------------------------------------------------------

`#187432` (RGB `24 116 50`) também colore a sombra dos cards em fundo
branco.

Texto do botão primário: `#FFFFFF`.

------------------------------------------------------------------------

## Neutros

### Escuros

  ----------------------------------------------------------------------------------------------------
  Token                   Hex                     Papel
  ----------------------- ----------------------- ----------------------------------------------------
  bg                      `#000000`               Fundo da página, header, footer, hero, menu mobile,
                                                  banner

  surface                 `#0B0B0B`               Card genérico, toast, modal

  raised                  `#121212`               Input

  ink                     `#0A0A0A`               Texto principal em seção clara

  line                    `#222222`               Borda de card e foco de campo

  hero still              `#010604`               Fallback do hero quando não há imagem (preto com um
                                                  fio de verde)

  hub card                `#0C1610`               Card do diagrama de soluções

  card escuro             `#161616` → `#0A0A0A`   `linear-gradient(165deg, #161616 0%, #0a0a0a 72%)`
  ----------------------------------------------------------------------------------------------------

### Claros

  Hex         Papel
  ----------- ----------------------------------------------------
  `#FFFFFF`   Seções de conteúdo (Home, Soluções) e cards claros
  `#F4F4F5`   Seções `paper` (Sobre) e "Zion" no logo escuro
  `#F3F4F6`   Faixa de clientes

### Texto

  Onde                                         Cor
  -------------------------------------------- ----------------------------------------------
  Título em fundo escuro                       `#FFFFFF`
  Corpo do hero                                `rgb(255 255 255 / 80%)`
  Link de navegação em repouso                 `rgb(255 255 255 / 72%)`
  Sublink do menu mobile                       `rgb(255 255 255 / 62%)`
  Rótulo interno do menu                       `rgb(255 255 255 / 45%)`
  Texto secundário no escuro (footer, apoio)   `#9CA3AF`
  Corpo em card escuro (Sobre)                 `#D4D4D8` (zinc-300)
  Título em fundo claro                        `#0A0A0A`
  Corpo em fundo claro                         `#52525B` (zinc-600) ou `#3F3F46` (zinc-700)
  Resumo curto em fundo claro                  `#71717A` (zinc-500)
  Placeholder de campo                         `#9CA3AF`

### Bordas brancas (só no escuro)

  Elemento                    Opacidade do branco
  --------------------------- ---------------------------------------------------
  Header                      10%
  Footer, divisória interna   5%
  Dropdown                    10%
  Separador do hero           20%
  Burger                      22%
  CTA outline                 borda 55%, fundo 10%; hover borda 100%, fundo 18%
  Trilho da timeline          32%

Overlay do hero (sobre a foto ou o vídeo):
`linear-gradient(180deg, rgb(0 0 0 / 60%) 0%, rgb(0 0 0 / 46%) 100%)`.

Overlay do modal: `rgb(0 0 0 / 65%)`.

------------------------------------------------------------------------

## Rótulos em seção clara

Em fundo branco ou `#F4F4F5`, o rótulo em caixa alta **não** usa
`#7CCF12`. Usa a escala esmeralda do Tailwind:

  Classe          Hex         Onde
  --------------- ----------- ---------------------------------
  `emerald-800`   `#065F46`   Maioria dos rótulos de seção
  `emerald-700`   `#047857`   Home e faixa de clientes
  `emerald-600`   `#059669`   Ícone em card claro de Soluções

Ícone de card claro (Soluções e Sobre) também pode ser `#1E8A3A` a 100%,
com fundo a 10% e borda a 18--22%.

Botão em fundo claro (variante outline escura): borda `#18181B`, fundo
`#FFFFFF`, texto `#0A0A0A`, hover `#F4F4F5`.

------------------------------------------------------------------------

## Feedback

  Estado    Cor         Borda do toast
  --------- ----------- ----------------
  Sucesso   `#7CCF12`   50%
  Erro      `#EF5350`   60%
  Aviso     `#F9A825`   60%

Fundo do toast: `#0B0B0B`. Texto: branco.

Foco de campo: anel `#7CCF12` a 45%.

------------------------------------------------------------------------

## Receita de glow

O glow é sempre o lima `#7CCF12`, em opacidade baixa, às vezes com um
fio do chartreuse.

Card escuro em repouso:

``` css
border: 1px solid rgb(124 207 18 / 0.2);
box-shadow:
  0 18px 36px rgb(0 0 0 / 0.38),
  0 0 24px rgb(124 207 18 / 0.06);
```

Card escuro no hover:

``` css
border-color: rgb(124 207 18 / 0.52);
box-shadow:
  8px 18px 36px rgb(30 138 58 / 0.34),
  0 0 28px rgb(124 207 18 / 0.2);
```

Card claro em repouso:

``` css
border: 1px solid rgb(30 138 58 / 0.22);
background: #fff;
box-shadow: 6px 10px 22px rgb(24 116 50 / 0.1);
```

Card claro no hover:

``` css
border-color: rgb(30 138 58 / 0.5);
box-shadow:
  8px 16px 32px rgb(30 138 58 / 0.36),
  4px 8px 14px rgb(24 116 50 / 0.18);
```

Dropdown:

``` css
background: #000;
border: 1px solid rgb(255 255 255 / 0.1);
/* pulso */
box-shadow:
  0 0 0 1px rgb(198 232 36 / 0.32),
  0 14px 36px rgb(0 0 0 / 0.62),
  0 0 22px rgb(198 232 36 / 0.14);
```

------------------------------------------------------------------------

## Ritmo das seções

  -----------------------------------------------------------------------
  Página                              Sequência de fundos
  ----------------------------------- -----------------------------------
  Home                                preto (hero) → branco → `#F3F4F6`
                                      (clientes) → preto (footer)

  Soluções                            preto (hero) → branco → preto →
                                      branco → preto (footer)

  Sobre                               preto (hero) → `#F4F4F5` → preto →
                                      `#F4F4F5` → preto (footer)

  Contato                             preto
  -----------------------------------------------------------------------

Header e footer ficam em `#000000`. O footer leva a foto com véu
`rgb(0 0 0 / 22%)` e divisória `rgb(255 255 255 / 5%)`.

------------------------------------------------------------------------

## Governança da paleta

Este documento deve ser tratado como a **fonte oficial de verdade da
identidade cromática do frontend**.

Ao criar ou alterar páginas e componentes:

1.  **Não criar uma nova cor se um token existente resolver o caso.**
2.  Preferir tokens semânticos (`bg`, `surface`, `raised`, `paper`,
    `ink`, `line`, `accent`, `accent-strong`, `nav`, `muted`) a valores
    HEX hardcoded.
3.  `#1E8A3A`, `#7CCF12` e `#C6E824` possuem funções diferentes e não
    devem ser usados como equivalentes.
4.  `#1E8A3A` é a referência para **ação sólida/CTA**.
5.  `#7CCF12` é a referência para **destaque de conteúdo, ícones,
    linhas, anéis, glow e microinterações**.
6.  `#C6E824` é a referência para **navegação ativa, marca e highlights
    luminosos associados à navegação**.
7.  Preto deve continuar dominante nas composições escuras. Verde é
    hierarquia e destaque, não fundo dominante.
8.  Não promover cores derivadas de gradientes, pulsos ou glows a tokens
    globais sem necessidade recorrente.
9.  Não usar `danger` ou `warning` como decoração; são exclusivamente
    cores semânticas.
10. Em novas implementações, glows devem derivar da cor canônica
    correspondente variando o **alpha**, e não introduzindo pequenas
    variações RGB.
11. Manter contraste suficiente entre fundo, texto, borda e estados
    interativos.
12. Evitar novos HEX espalhados pelos componentes. Se uma nova cor
    realmente for necessária e recorrente, ela deve primeiro ser
    documentada e adicionada ao design system.

### Fonte de verdade técnica

Para resolver divergências, usar esta ordem:

1.  `PALETA_CORES.md` --- especificação cromática consolidada;
2.  `src/styles/index.css` --- implementação dos tokens;
3.  componentes em `src/` --- usos específicos;
4.  `.cursor/06_IDENTIDADE_VISUAL.md` --- direção e intenção visual;
5.  demais documentos `.cursor/` --- contexto e histórico.

`dist/` e `node_modules/` **não são fontes de definição da identidade
visual**.

------------------------------------------------------------------------

## Classificação das cores

### Tokens estruturais

  Token               Valor       Responsabilidade
  ------------------- ----------- -----------------------------
  `--color-bg`        `#000000`   Fundo principal
  `--color-surface`   `#0B0B0B`   Cards, modais e superfícies
  `--color-raised`    `#121212`   Elementos elevados e campos
  `--color-paper`     `#F4F4F5`   Fundo claro alternativo
  `--color-ink`       `#0A0A0A`   Texto em fundo claro
  `--color-line`      `#222222`   Bordas e divisórias
  `--color-muted`     `#9CA3AF`   Texto secundário

### Tokens de marca

  -------------------------------------------------------------------------
  Token                     Valor                   Responsabilidade
  ------------------------- ----------------------- -----------------------
  `--color-accent-strong`   `#1E8A3A`               CTA e ação sólida

  `--color-accent`          `#7CCF12`               Destaque tecnológico

  `--color-nav`             `#C6E824`               Navegação e marca

  `--color-accent-ink`      `#062400`               Texto sobre accent
                                                    quando necessário
  -------------------------------------------------------------------------

### Cores auxiliares

As cores abaixo existem para usos específicos e **não devem ser tratadas
como novas cores primárias da marca**:

  Cor         Uso
  ----------- ------------------------------
  `#219440`   Hover do CTA
  `#187432`   Hover profundo/sombra verde
  `#6FD80F`   Gradiente da palavra "Group"
  `#3D9A08`   Gradiente da palavra "Group"
  `#1B8500`   Gradiente da palavra "Group"
  `#D6FF6A`   Pulso/glow
  `#D2FF82`   Borda luminosa da timeline
  `#F4FFC4`   Pico luminoso
  `#010604`   Fallback específico do hero
  `#0C1610`   Card específico do hub
  `#F3F4F6`   Faixa clara de clientes

### Cores semânticas

  Token               Valor       Uso
  ------------------- ----------- -------------
  `--color-danger`    `#EF5350`   Erro/perigo
  `--color-warning`   `#F9A825`   Aviso

O estado de sucesso pode utilizar `#7CCF12`, conforme a implementação
atual.

------------------------------------------------------------------------

## Regra canônica dos três verdes

A distinção abaixo é obrigatória para preservar a identidade:

``` text
#1E8A3A  → AÇÃO
            botão principal, CTA, áreas sólidas pequenas

#7CCF12  → DESTAQUE
            texto destacado, ícone, linha, borda, glow,
            timeline, hub e microinteração

#C6E824  → NAVEGAÇÃO / MARCA
            menu ativo, hover de navegação, underline,
            elementos luminosos ligados à marca
```

**Não intercambiar os três verdes apenas por proximidade visual.**

------------------------------------------------------------------------

## Regra para o Cursor e novas implementações

Ao trabalhar com a identidade visual deste projeto:

-   ler este arquivo antes de alterar cores;
-   verificar os tokens existentes antes de adicionar HEX/RGB;
-   preservar a função semântica dos três verdes;
-   respeitar o ritmo de fundos já estabelecido entre seções;
-   reutilizar receitas de borda, transparência e glow já documentadas;
-   não refatorar a paleta inteira para implementar uma alteração
    pontual;
-   alterar somente o necessário;
-   não substituir tokens consolidados por cores arbitrárias do
    Tailwind;
-   evitar regressão visual nas páginas existentes;
-   se uma nova cor for indispensável, justificar seu papel antes de
    incorporá-la ao design system.

### Regra central

> **Preto estrutura. Branco cria contraste. `#1E8A3A` comunica ação.
> `#7CCF12` cria destaque tecnológico. `#C6E824` identifica navegação e
> marca.**

Essa relação deve permanecer consistente em todo o produto.
