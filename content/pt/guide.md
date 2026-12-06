---
title: Primeiros passos
description: Tudo o que você precisa saber para começar a usar este template incrível
topic: Guia
category: Guia
authors:
  - name: Shaun
    avatar: shaun.png
tags:
  - tutorial
  - guia
updatedAt: 2026-12-03T15:53:07.000Z
createdAt: 2026-12-03T15:53:07.000Z
---

> Nota: Esta página foi traduzida com o uso de inteligência artificial.

## Visão geral

Este template é mais indicado para sites estáticos, como **documentações** e **portfólios**, que se beneficiam do uso de Markdown.

A stack é composta por Vue.js e Nuxt.js como tecnologias centrais do template e por Nuxt Content para o gerenciamento de conteúdo, complementados pelo Tailwind CSS como biblioteca de estilos.

## Instalação

Para começar, clone o template do projeto a partir do GitHub.

```
git clone https://github.com/data-miner00/nuxt-content-template.git
```

O arquivo `pnpm-lock.yaml` foi gerado com o [Node.js](https://nodejs.org) 20.9.0, por isso é recomendável usar a mesma versão.

Se você usa o [Nix](https://nixos.org/download.html), entre no shell do Nix. O arquivo `shell.nix` na raiz do projeto fornece o Node.js 20.9.0 e o pnpm 10, então não é preciso instalar nenhum dos dois separadamente.

```
nix-shell
```

Em seguida, instale as dependências com o [Pnpm](https://pnpm.io).

```
pnpm i --frozen-lockfile
```

A opção `--frozen-lockfile` instala exatamente as versões fixadas em `pnpm-lock.yaml` e, em vez de atualizar o lockfile, é interrompida com um erro.

Use o Pnpm em vez do [Npm](https://npmjs.com/) ou do [Yarn](https://yarnpkg.com/). Eles ignoram o `pnpm-lock.yaml` e resolvem por conta própria os intervalos de versões do `package.json`, o que traz versões mais recentes do Nuxt e do Nuxt Content para as quais este template ainda não foi atualizado.

Depois, copie o arquivo de ambiente de exemplo e substitua os valores pelos seus.

```
cp .env.example .env
```

`NUXT_PUBLIC_SITE_URL` é o endereço em que o site será publicado. Ele é usado nos links canônicos, nas prévias em redes sociais e no sitemap, que recorrem a `https://example.com` quando ele não está definido. `NUXT_INDEXABLE` determina se os mecanismos de busca podem indexar o site. Quando não está definido, a indexação só é permitida em builds de produção.

Quando a instalação terminar, inicie o servidor de desenvolvimento com o comando `dev`.

```
pnpm dev
```

## Antes de escrever

Antes de escrever qualquer artigo em um arquivo `.md`, é aconselhável adicionar o frontmatter que descreve o artigo, para que ele possa ser usado na montagem do layout de cada página. Há um exemplo de frontmatter no arquivo `/templates/frontmatter.yml`. Trata-se, em essência, de um conjunto de propriedades personalizadas relacionadas ao artigo.

```yaml
title: Título do artigo
description: O subtítulo que descreve o título com mais detalhes e deve ser escrito como uma frase comum, só com a inicial maiúscula
topic: Tópico
category: Categoria
authors:
  - name: Contributor 1
    avatar: contrib_1.png
  - name: Contributor 2
    avatar: contrib_2.png
tags:
  - tutorial
  - guia
  - cola
updatedAt: 2022-11-18T11:37:49.432Z
createdAt: 2022-11-18T11:37:49.432Z
```

As propriedades recomendadas são as seguintes:

- `title`: O título (h1) do artigo ou tópico.
- `description`: Uma definição mais longa que descreve a intenção e o objetivo do artigo.
- `category`: O tema principal do artigo.
- `tags`: Uma lista de tags relacionadas ao artigo.
- `createdAt`: A data e hora de criação do artigo.
- `updatedAt`: A data e hora de modificação do artigo.

No entanto, fique à vontade para adicionar outros campos personalizados que façam sentido para você.

Este template executa o Nuxt Content no modo orientado a documentos (a opção `documentDriven` em `nuxt.config.ts`), que busca sozinho o artigo correspondente à URL atual. Os campos do artigo podem então ser lidos a partir do `page` retornado pelo composable `useContent`, da mesma forma que `pages/[...slug].vue` faz.

```vue
<script setup lang="ts">
const { page } = useContent();
</script>

<template>
  <h1>{{ page?.title }}</h1>
</template>
```

O exemplo acima demonstra o acesso ao atributo personalizado `title` do frontmatter do artigo. Os outros valores definidos podem ser obtidos da mesma forma.

## Escrevendo conteúdo

No Nuxt, cada arquivo `.vue` dentro da pasta `/pages` é mapeado diretamente para o caminho correspondente ao nome do arquivo a partir da raiz. Por exemplo, `pages/home.vue` é mapeado para `/home` na aplicação.

Com o Nuxt Content, também é possível mapear arquivos `.md` da pasta `/content` diretamente para a raiz. Para que isso funcione, é necessário colocar um arquivo `[...slug].vue` dentro da pasta `/pages`.

Se houver conflito de nomes entre um arquivo `.md` da pasta `/content` e um arquivo `.vue` da pasta `/pages`, o arquivo `.vue` da pasta `/pages` terá precedência e anulará a declaração do arquivo `.md`.

A propósito, esta página (`/guide`) foi escrita em `.md` dentro da pasta `/content` e depois renderizada com estilos e layout predefinidos.

### Sumário

Por padrão, o Nuxt Content renderiza apenas `<h2>` e `<h3>` no sumário e ignora qualquer `<h1>` presente no Markdown, porque o `<h1>` é reconhecido como o título principal do artigo ou da página. Semanticamente, todos os títulos seguintes do artigo devem começar a partir do `<h2>`. Por isso, é recomendável usar títulos `<h2>` e de níveis inferiores ao escrever.

Este template renderiza apenas as tags `<h2>` no sumário. Para visualizar isso, considere o seguinte exemplo de estrutura de títulos em um artigo.

```
├─ Título 1
│  ├─ Subtítulo A
│  ├─ Subtítulo B
│  └─ Subtítulo C
├─ Título 2
│  ├─ Subtítulo A
│  ├─ Subtítulo B
│  └─ Subtítulo C
├─ Título 3
└─ Título 4
```

No sumário, o conteúdo gerado será o seguinte.

```
├─ Título 1
├─ Título 2
├─ Título 3
└─ Título 4
```

Para incluir também os subtítulos, abra `components/TableOfContent.vue` e descomente o bloco marcado com “Uncomment the code below to render secondary title”.

A parte inferior do sumário também mostra quando o artigo foi atualizado pela última vez. A data vem do campo `updatedAt` do frontmatter e é formatada no idioma ativo, então `2026-10-27T13:25:15.205Z` aparece como “October 27, 2026” em inglês, “27 octobre 2026” em francês e “27 de outubro de 2026” em português. Omita `updatedAt` para ocultá-la.

```yaml
---
title: Primeiros passos
updatedAt: 2026-10-27T13:25:15.205Z
---
```

### Ordenando o conteúdo

Por padrão, a ordenação é alfabética. Para personalizá-la, adicione um número seguido imediatamente de `.` no início do nome do arquivo, como em `1.Introduction.md`, e incremente a contagem nos arquivos seguintes.

```[Estrutura de diretórios] {1}
content/
  1.frameworks/
    1.vue.md
    2.nuxt.md
  2.examples/
    1.vercel.md
    2.netlify.md
    3.heroku.md
    index.md
```

### Imagens

![minha imagem legal](/images/demo.png)

É assim que uma imagem em formato retrato aparece no texto. Ela é alinhada à esquerda e se estende até a largura máxima disponível. As imagens que serão servidas junto com a aplicação podem ser colocadas no diretório `public`. Por exemplo, as imagens da pasta `/public/images` podem ser acessadas diretamente pelo caminho `/images/img.jpg`.

```md
![minha imagem legal](/images/demo.png)
```

Uma imagem em formato paisagem provavelmente ocupará toda a largura do contêiner se tiver resolução suficiente.

![minha imagem legal em formato paisagem](/images/demo_landscape.png)

Já as imagens localizadas na pasta `/assets/images` precisam ser processadas pelas ferramentas de build. Para que sejam incluídas no resultado final, referencie-as no código-fonte com `require` ou qualquer outra forma de importação.

```vue
<template>
  <img :src="require('~/assets/images/img.jpg')" />
</template>
```

### Tabelas

Esta é a aparência padrão de uma tabela.

| Idade | Pessoa 1 | Pessoa 2 | Pessoa 3 | Média |
| ----- | -------- | -------- | -------- | ----- |
| 8     | 6        | 7        | 5        | 6     |
| 10    | 6.5      | 7.5      | 8.5      | 7.5   |
| 12    | 8        | 9        | 10       | 9     |

### Teclado

As teclas do teclado podem ser representadas com a tag HTML `<kbd>`, como <kbd>Esc</kbd>, <kbd>Enter</kbd> e <kbd>Ctrl</kbd>.

### Suporte a LaTeX

Este template também oferece suporte a $\LaTeX$. Escreva belas equações no Markdown com facilidade!

```latex [Equação de Schrödinger]
\begin{equation}
  i \hbar \frac{\partial}{\partial t} \Psi \big(\textbf{r}, t) = \left[- \frac{\hbar^2}{2m}\nabla^2 + V(\textbf{r})\right]\Psi(\textbf{r}, t)
\end{equation}
```

O código $\LaTeX$ da equação de Schrödinger mostrado acima será renderizado como a seguir.

$$
\begin{equation}
  i \hbar \frac{\partial}{\partial t} \Psi \big(\textbf{r}, t) = \left[- \frac{\hbar^2}{2m}\nabla^2 + V(\textbf{r})\right]\Psi(\textbf{r}, t)
\end{equation}
$$

Aqui está outro exemplo, uma matriz renderizada com $\LaTeX$.

```latex
\begin{pmatrix*}[r]
    -1 & 2 & 3 \\
    4 & -5 & 6 \\
    7 & 8 & -9
\end{pmatrix*}
```

$$
\begin{pmatrix*}[r]
    -1 & 2 & 3 \\
    4 & -5 & 6 \\
    7 & 8 & -9
\end{pmatrix*}
$$

## Estilização

Este template abre bastante espaço para personalização, além do que já é oferecido pelo Nuxt, pelo Nuxt Content, pelo TailwindCSS e por alguns toques meus para deixá-lo ótimo.

### Conteúdo

O conteúdo do artigo foi estilizado com o plugin Typography do Tailwind (`@tailwindcss/typography`), que oferece um conjunto de estilos predefinidos suficiente para deixar o artigo elegante e agradável de ler. O estilo pode ser personalizado na tag `<article>` em `/pages/[...slug].vue` com a palavra-chave `prose`.

Para estilizar um `<h2>` dentro do bloco do artigo, adicione o prefixo `prose-h2:` ao estilo, no mesmo bloco em que `prose` está definido na classe.

```html
<article class="prose prose-stone prose-h2:text-blue-400" />
```

Além disso, para modificar a forma como o Markdown é convertido em componentes Vue para renderização, crie os elementos Prose específicos dentro da pasta `/components/content`. O Nuxt usará automaticamente esses elementos para renderizar o conteúdo Markdown. A lista de substituições disponíveis inclui `ProseCode`, `ProseH1`, `ProseA` etc. A lista completa pode ser consultada no [repositório oficial no GitHub](https://github.com/nuxt/content/tree/main/src/runtime/components/Prose).

Para sua referência, alguns exemplos de elementos Prose substituídos neste template são `ProseCode`, `ProseH2` e `ProseH3`, que podem ser encontrados na pasta `/components/content`.

### Componentes personalizados

O Nuxt Content permite criar componentes personalizados que podem ser incorporados ao Markdown e renderizados junto com ele como HTML. Há algumas sintaxes para usar componentes personalizados no Markdown. A primeira delas é a sintaxe MDC.

Os **componentes inline** são usados colocando dois-pontos antes do nome do componente. Isso renderiza na página um componente que não recebe props nem filhos.

```
:my-component
```

Os **componentes de bloco** são usados colocando dois-pontos duplos antes do nome do componente, seguidos de outros dois-pontos duplos de fechamento para indicar o fim do componente. Um componente de bloco é aquele que aceita conteúdo Markdown ou outro componente como conteúdo do seu slot.

```
::card
Olá, mundo
::
```

O **aninhamento** é suportado nos componentes de bloco, como a seguir.

```
::hero
  :::card
    Um card aninhado
    ::card
      Um card superaninhado
    ::
  :::
::
```

Para renderizar conteúdo em um **slot nomeado** dentro do componente, use o padrão `#slot-name` para indicar qual conteúdo será renderizado em qual slot.

```
::card
O texto padrão do slot

#description
Isto será renderizado dentro do slot `description` do componente.
::
```

Para um componente personalizado que aceita **props**, basta colocar os pares de chave e valor desejados entre chaves logo após o nome do componente.

```
::alert{type="warning" color="default"}
O componente **alert**
::
```

Outra forma de passar props para um componente personalizado é o **método YAML**, demonstrado abaixo.

```
::alert
---
type: warning
color: default
---
O componente **alert**
::
```

Aqui está um pequeno exemplo de uso de um componente personalizado com a sintaxe MDC. O componente personalizado chamado `Card.vue` é usado na demonstração a seguir.

```
::card{title="Título incrível!" footer="Este é um rodapé discreto"}
Este é um parágrafo de exemplo que é **passado** para o **slot padrão** do card personalizado para ser renderizado.
::
```

O trecho de código acima terá seu conteúdo renderizado como abaixo.

::card{title="Título incrível!" footer="Este é um rodapé discreto"}
Este é um parágrafo de exemplo que é **passado** para o **slot padrão** do card personalizado para ser renderizado.
::

### Tema escuro

Este template usa o modo escuro do Tailwind baseado em classes para os temas. Um componente de troca de tema pronto para uso já está incluído. Ele usa o composable [useColorMode](https://color-mode.nuxtjs.org/) do Nuxt Color Mode para cuidar da troca de tema e manter a preferência salva por meio da API Local Storage do navegador. É incrivelmente prático.

```ts
const colorMode = useColorMode();

colorMode.preference = "dark";
colorMode.preference = "light";
colorMode.preference = "system";
```

### Blocos de código

O estilo dos blocos de código pode ser modificado a seu gosto na seção `content` do arquivo de configuração `nuxt.config.ts`.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  content: {
    documentDriven: { navigation: false },
    highlight: {
      theme: {
        default: "github-light",
        dark: "github-dark",
      },
      preload: ["cpp", "csharp", "rust", "wenyan"],
    },
  },
});
```

Na seção `highlight`, você pode escolher o tema que renderizará os blocos de código tanto no modo claro quanto no escuro. O Nuxt Content usa o [Shiki](https://github.com/shikijs/shiki) para destacar o código, e ele vem com uma grande variedade de [temas populares](https://github.com/shikijs/shiki/blob/main/docs/themes.md) prontos para uso.

Por padrão, o destaque de sintaxe está disponível apenas para um conjunto limitado de linguagens, como HTML, JavaScript, TypeScript e Vue. Para ativar o destaque da linguagem de sua escolha, basta adicionar o [identificador da linguagem](https://github.com/shikijs/shiki/blob/main/docs/languages.md) ao array `preload`.

### Tailwind no Markdown

Como o Tailwind foi configurado em `tailwind.config.js` para observar os estilos nos arquivos `.md`, ele pode ser usado livremente em qualquer parte do arquivo. Por exemplo, se quiser estilizar uma palavra específica com a classe `text-pink-400` do Tailwind, basta envolvê-la em uma tag HTML span e atribuir a ela o nome da classe.

```md
## Meu título supérfluo

Lorem <span class="text-pink-400">ipsum</span> dolor sit amet, adispicing elit.
```

Outra forma de estilizar um texto inline é usar a sintaxe mostrada abaixo. Ela é mais simples e limpa do que o exemplo anterior.

```md
Lorem [ipsum]{.text-pink-400} dolor sit amet, adispicing elit.
```

## Internacionalização

A internacionalização já vem integrada a este template com a ajuda do [Nuxt i18n](https://v8.i18n.nuxtjs.org/). O componente de troca de idioma também está incluído e permite alternar com facilidade e fluidez entre os idiomas disponíveis (neste caso, inglês, francês, tcheco e português).

A URL dos idiomas que não são o padrão recebe como prefixo o código do idioma, enquanto o idioma padrão não precisa de prefixo.

### Definindo palavras

As traduções são armazenadas em um arquivo JSON separado para cada idioma dentro da pasta `locales`. Isso as mantém fora do `nuxt.config.ts` e fáceis de manter à medida que o **vocabulário cresce**. Cada idioma é registrado em `nuxt.config.ts` junto com o arquivo que contém suas palavras.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  i18n: {
    langDir: "locales",
    locales: [
      {
        code: "en",
        file: "en.json",
      },
      {
        code: "fr",
        file: "fr.json",
      },
    ],
    lazy: true,
    defaultLocale: "en",
  },
});
```

O código acima diz ao Nuxt para procurar as palavras em inglês em `locales/en.json` e as palavras em francês em `locales/fr.json`. Com a opção `lazy` ativada, apenas o arquivo do idioma ativo é carregado.

Para definir uma palavra, adicione a mesma chave a todos os arquivos de idioma com o respectivo valor traduzido. As chaves podem ser aninhadas para agrupar palavras relacionadas.

```json [locales/en.json]
{
  "tableOfContent": {
    "title": "In this article"
  }
}
```

```json [locales/fr.json]
{
  "tableOfContent": {
    "title": "Dans cet article"
  }
}
```

A palavra pode então ser usada em qualquer lugar dentro do `<template>`, passando sua chave para a função `$t` e usando pontos para acessar chaves aninhadas.

```vue
<template>
  <h3>{{ $t("tableOfContent.title") }}</h3>
</template>
```

Com isso, o Nuxt renderiza “In this article” ou “Dans cet article”, dependendo do idioma ativo.

### Mensagens inline

Quando são poucas palavras, elas também podem ser definidas diretamente em `nuxt.config.ts`, em `vueI18n.messages`, sem criar nenhum arquivo de idioma.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  i18n: {
    vueI18n: {
      messages: {
        en: {
          welcome: "Welcome",
        },
        fr: {
          welcome: "Bienvenue",
        },
      },
    },
  },
});
```

Elas são usadas da mesma forma, com `$t("welcome")`, mas o arquivo de configuração logo se torna difícil de manter à medida que o vocabulário cresce. É por isso que este template mantém todas as palavras nos arquivos de idioma.

### Placeholders e texto formatado

Nem toda tradução é uma simples string. Algumas frases contêm um valor que só é conhecido em tempo de execução, outras precisam de marcação no meio do texto e outras nunca chegam a aparecer na tela. Esta seção mostra como o template lida com cada caso.

#### Placeholders nomeados

Coloque um nome entre chaves para deixar uma lacuna na mensagem e depois passe o valor dele como segundo argumento de `$t`. A linha de copyright no rodapé usa isso para exibir o ano atual.

```json [locales/en.json]
{
  "footer": {
    "copyright": "Templatr © {year} by Shaun. All rights unreserved."
  }
}
```

```vue [components/VFooter.vue]
<script setup lang="ts">
const date = new Date();
</script>

<template>
  <footer>{{ $t("footer.copyright", { year: date.getFullYear() }) }}</footer>
</template>
```

Cada idioma pode colocar `{year}` onde sua gramática exigir, então não é preciso dividir a frase em pedaços e juntá-los de novo no template.

#### Marcação dentro de uma frase

Quando parte de uma frase precisa de um elemento próprio, como o “Nuxt” em verde no título principal, use o componente `<i18n-t>` em vez de `$t`. Cada placeholder da mensagem é preenchido por um slot de mesmo nome.

```json [locales/en.json]
{
  "homePage": {
    "landing": {
      "title": "{nuxt} Content Template"
    }
  }
}
```

```json [locales/fr.json]
{
  "homePage": {
    "landing": {
      "title": "Modèle {nuxt} Content"
    }
  }
}
```

```vue [pages/index.vue]
<template>
  <i18n-t keypath="homePage.landing.title" scope="global" tag="h1">
    <template #nuxt>
      <span class="text-green-500">Nuxt</span>
    </template>
  </i18n-t>
</template>
```

`keypath` é a chave da mensagem, `scope="global"` a procura nos arquivos de idioma e `tag` é o elemento que envolve o resultado. Observe que “Nuxt” vem primeiro em inglês, mas em segundo lugar em francês. O slot acompanha o placeholder onde quer que ele esteja, então cada idioma mantém sua ordem natural das palavras.

#### Atributos traduzidos

Textos que não são visíveis na página, como `aria-label` e `title`, ainda são lidos por leitores de tela e exibidos em tooltips, portanto também devem ser traduzidos. Vincule o atributo com dois-pontos para que seu valor seja tratado como uma expressão e chame `$t` dentro dele.

```vue [components/VHeader.vue]
<template>
  <nav :aria-label="$t('header.primary_navigation')">
    <!-- ... -->
  </nav>
</template>
```

Sem os dois-pontos, o atributo conteria o texto literal `$t('header.primary_navigation')`.

#### Mensagens vinculadas

Quando duas chaves devem sempre dizer a mesma coisa, aponte uma para a outra com `@:` seguido da chave. É assim que o mapa do site no rodapé reutiliza os rótulos de navegação do cabeçalho, de modo que renomear “Guide” no cabeçalho também o renomeia no rodapé.

```json [locales/en.json]
{
  "header": {
    "guide": "Guide"
  },
  "footer": {
    "sitemap": {
      "guide": "@:header.guide"
    }
  }
}
```

`$t("footer.sitemap.guide")` agora retorna “Guide”. O vínculo é resolvido dentro do idioma ativo, então ele retorna a palavra em francês quando a página está em francês.

#### Nome do site traduzido

O nome e a descrição do site usados na aba do navegador, nos resultados de busca e nas prévias de links são traduzidos por meio do componente `<SeoKit>` em `app.vue`. O composable `useI18n` fornece `t`, que funciona como `$t`, mas também pode ser chamado dentro de `<script setup>`, e `locale`, o código do idioma ativo.

```vue [app.vue]
<script setup lang="ts">
const { t, locale } = useI18n();
</script>

<template>
  <NuxtLayout>
    <SeoKit
      :site-name="t('site.name')"
      :site-description="t('site.description')"
      :language="locale"
    />
    <NuxtPage />
  </NuxtLayout>
</template>
```

Passar `locale` para `language` mantém o atributo `lang` da página em sincronia com o idioma ativo. As páginas que não têm `description` no frontmatter recorrem à descrição traduzida do site, que é definida com `useSeoMeta` em `pages/[...slug].vue`.

### I18n no Nuxt Content

Para oferecer suporte à internacionalização dos conteúdos em Markdown do Nuxt Content, crie dentro da pasta `content` uma pasta com o código do idioma que não é o padrão e reproduza nela a estrutura da pasta base.

Por exemplo, dada a seguinte estrutura de arquivos com conteúdos em inglês, os conteúdos em francês podem ser organizados da seguinte maneira.

De:

```[Estrutura de diretórios]
├─ content
│  ├─ blogs
│  │  ├─ blog1.md
│  │  └─ blog2.md
│  ├─ demo.md
│  └─ guide.md
```

Para:

```[Estrutura de diretórios]
├─ content
│  ├─ blogs
│  │  ├─ blog1.md (inglês)
│  │  └─ blog2.md (inglês)
│  ├─ fr
│  │  ├─ blogs
│  │  │  ├─ blog1.md (francês)
│  │  │  └─ blog2.md (francês)
│  │  ├─ demo.md (francês)
│  │  └─ guide.md (francês)
│  ├─ demo.md (inglês)
│  └─ guide.md (inglês)
```

Com isso, aproveitamos o comportamento da URL com prefixo dos idiomas que não são o padrão, e isso resolve o problema. Não é a solução mais elegante, mas funciona por enquanto.

### Links internacionalizados

Para garantir que todos os links do site correspondam às suas versões em cada idioma, precisamos pré-processá-los com o composable `useLocalePath`. Veja como fica no código.

```vue
<script setup lang="ts">
const localePath = useLocalePath();
</script>

<template>
  <NuxtLink to="/careers">Antes do i18n</NuxtLink>
  <!-- alterado para -->
  <NuxtLink :to="localePath('/careers')">Depois do i18n</NuxtLink>
</template>
```

Isso garante que, quando você estiver no contexto em inglês, o link leve à página normal `/careers`, enquanto no contexto em francês ele aponte para `/fr/careers`, a versão em francês.

## Referências no estilo APA

Além disso, este template também inclui um componente simples de citação no estilo APA que pode ser usado no arquivo Markdown com a sintaxe MDC. Os exemplos e estilos foram elaborados com base neste [artigo do Scribbr](https://www.scribbr.com/apa-examples/website/).

```
::apa-reference
---
authors:
  - Greenhouse, S
date: 2020, July 30
title: The coronavirus pandemic has intensified systemic economic racism against black Americans
publisher: The New Yorker
url: https://www.newyorker.com/news/news-desk/the-pandemic-has-intensified-systemic-economic-racism-against-black-americans
source: newspaper
---
::
```

### Exemplos

<!-- prettier-ignore-start -->
::apa-reference
---
authors: 
  - Greenhouse, S
date: 2020, July 30
title: The coronavirus pandemic has intensified systemic economic racism against black Americans
publisher: The New Yorker
url: https://www.newyorker.com/news/news-desk/the-pandemic-has-intensified-systemic-economic-racism-against-black-americans
source: newspaper
---
::

::apa-reference
---
authors:
  - Lee, C
date: 2020, February 19
title: A tale of two reference formats
publisher: APA Style Blog
url: https://apastyle.apa.org/blog/two-reference-formats
source: blogs
---
::

::apa-reference
---
authors:
  - Rowlatt, J
date: 2020, October 19
title: Could cold water hold a clue to a dementia cure?
publisher: BBC News
url: https://www.bbc.com/news/health-54531075
source: online-news
---
::

::apa-reference
---
organization: Scribbr
date: n.d.
title: How to cite a website in APA style
url: https://www.scribbr.com/apa-examples/website/
source: websites
---
::

::apa-reference
---
date: 2020, October 19
title: "The countdown: A prophecy, crowds and a TikTok takedown"
publisher: BBC News
url: https://www.bbc.com/news/election-us-2020-54596667
source: online-news
---
::
<!-- prettier-ignore-end -->
