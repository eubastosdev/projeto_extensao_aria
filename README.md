**Português** · [English](README.en.md)

# Web para Todos

**Acessibilidade digital começa quando todas as pessoas são consideradas.**

Site educativo sobre acessibilidade digital, criado como projeto de extensão universitária. Ele explica as barreiras que pessoas com deficiência encontram na web e deixa o visitante comparar, na prática, uma interface com barreira e a versão corrigida.

**No ar:** [webparatodos.vercel.app](https://webparatodos.vercel.app)

## Por que este projeto existe

Estudar, trabalhar e acessar serviços depende cada vez mais da internet, mas muitas interfaces supõem que todos enxergam, ouvem e usam o mouse da mesma forma. Uma imagem sem descrição ou um vídeo sem legenda já bastam para impedir alguém de concluir uma tarefa.

Essas barreiras não estão nas pessoas: vêm de escolhas de projeto. Por isso, o site apresenta o problema e também formas de resolvê-lo.

## O que você encontra no site

- **Acessibilidade:** o que é e os quatro princípios da WCAG
- **Pessoas e barreiras:** exemplos ligados à visão, à audição, à mobilidade e à compreensão
- **Vídeo:** apresentação com legenda e transcrição; a versão em Libras está em produção
- **Laboratório:** compare uma barreira com a alternativa acessível e veja o código
- **Quiz:** revisão das ideias principais
- **Workshop:** roteiro para levar o tema a turmas e eventos

O conteúdo é voltado ao público geral, a estudantes, a educadores e a quem cria produtos digitais.

## Recursos de acessibilidade

- Navegação completa por teclado, com foco visível
- Estrutura semântica
- Ajuste do tamanho do texto, alto contraste e destaque de links
- Preferências de leitura salvas no navegador
- Respeito a `prefers-reduced-motion`

### Como foi verificado

- **axe-core**, com as regras da WCAG 2.2 nível AA, em telas de 320, 375, 768, 1024 e 1280 px: nenhuma violação
- **Teste manual** da navegação pela tecla Tab, do contraste do foco, do texto ampliado ao máximo e do modo de alto contraste
- **Player** testado com o vídeo real e a legenda

O site **ainda não foi testado** com leitores de tela reais nem por pessoas com deficiência. Testes automáticos encontram só parte dos problemas.

## Tecnologias

HTML5 · CSS3 · JavaScript · WebVTT, sem framework nem build

## Como executar

Clone o repositório e abra o arquivo `projeto_extensao_aria/index.html` no navegador:

```bash
git clone https://github.com/eubastosdev/projeto_extensao_aria.git
```

Para avançar o vídeo pela barra de tempo, use um servidor local que aceite requisições parciais, como a extensão Live Server do VS Code.

## Estrutura

```text
index.html         Página única, com todas as seções
css/styles.css     Estilos, alto contraste e telas pequenas
js/main.js         Ajustes de leitura, laboratório, quiz e player
images/            Ícone do site e capas dos vídeos
legendas/          Legenda em .vtt (usada pelo player) e .srt
videos/            Vídeo principal
```

Quando `videos/video-libras.mp4` for adicionado, o site passará a exibi-lo ao lado do vídeo principal, com reprodução sincronizada.

## Autoria e licenças

Criado por **Luiz Ricardo** ([@eubastosdev](https://github.com/eubastosdev)).

- **Código:** [Licença MIT](LICENSE-MIT.txt)
- **Textos, roteiro, legendas e ilustrações:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Você pode compartilhar e adaptar, inclusive comercialmente, desde que dê o crédito, inclua o link da licença e indique as alterações
- **Vídeo principal:** gerado na HeyGen, com avatar e voz sintéticos, a partir de roteiro autoral; o arquivo segue os termos da HeyGen

Os detalhes estão em [LICENSE.md](LICENSE.md).

## Referências

- [WCAG em resumo, W3C WAI](https://www.w3.org/WAI/standards-guidelines/wcag/glance/)
- [Mídia acessível, W3C WAI](https://www.w3.org/WAI/media/av/)
