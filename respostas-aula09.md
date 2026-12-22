1.  O parágrafo `.resumo` herda da classe `.apresentacao` as
    propriedades `font-family`, `font-size` e `line-height`, caso não
    possua valores próprios definidos. O tamanho da fonte influencia
    diretamente a altura da linha. Assim, quanto maior o `font-size`,
    maior poderá ser a altura da linha, dependendo do valor de
    `line-height`.

2.  A abreviação `font` pode remover um itálico anterior porque, ao ser
    utilizada, redefine várias propriedades da fonte. Se `font-style`
    não for especificado, seu valor padrão será `normal`, substituindo o
    `italic` definido anteriormente.

3.  `white-space`: controla como os espaços e as quebras de linha são
    tratados no texto.

    `overflow-wrap`: permite quebrar palavras muito grandes para evitar
    que ultrapassem os limites do elemento.

    `text-overflow`: define como indicar um texto que ultrapassa o
    espaço disponível, como utilizando reticências (`...`).

    Cada propriedade tem uma função diferente: controlar espaços,
    quebrar palavras e indicar textos cortados.

4.  `inline`: os elementos ficam na mesma linha e não permitem definir
    largura e altura normalmente.

    `block`: ocupam toda a largura disponível e começam em uma nova
    linha, permitindo definir largura e altura.

    `inline-block`: ficam na mesma linha, mas permitem definir largura e
    altura.

    A diferença entre `display: none` e `visibility: hidden` é que o
    primeiro remove o elemento do espaço ocupado na página, enquanto o
    segundo apenas o esconde, mantendo seu espaço reservado.

5.  A propriedade `box-shadow` cria uma sombra ao redor de um elemento.
    Ela possui quatro características principais: deslocamento
    horizontal, deslocamento vertical, desfoque (blur), propagação
    (spread) e cor.

    Essa sombra não substitui a margem porque não altera o
    posicionamento nem o espaço ocupado pelo elemento. Também não
    substitui o foco do teclado, pois é apenas um efeito visual e não
    indica, por si só, qual elemento está selecionado para navegação
    pelo teclado.
