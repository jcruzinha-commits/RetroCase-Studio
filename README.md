# RetroCase Studio v1.2 — The Media Expansion Update

**Da capa à estante.**  
Created by JCruzinha & Argus

Pré-visualiza as tuas capas, estojos, discos, cassetes e cartuchos em 3D. Abre as caixas para conferir o interior e reúne até quatro títulos na mesma imagem. Funciona localmente num navegador, sem instalação nem ligação à Internet.

![Caixa de CD grossa com um disco em cada metade](imagens/fatbox.png)

## Começar

1. Abre o ficheiro `index.html` no navegador.
2. Escolhe o tipo de caixa no menu superior.
3. Carrega uma capa completa ou apenas a frente, o verso ou a lombada. Se necessário, ajusta as **Dobras**.
4. Abre **Interiores** para personalizares os cartuchos, manuais, discos, cassetes VHS e capas interiores. Nas caixas K7, o botão é **Cartucho** ou **Cassete**. Aplica as alterações à caixa.
5. Arrasta para rodar e usa a roda do rato ou dois dedos para ampliar. Escolhe **Exportar PNG** para guardar o resultado.

## Tipos de caixa

| Caixa | Conteúdo |
| --- | --- |
| Cassette Case (K7) | Cassete áudio, Game Gear SEGA e Game Gear Codemasters |
| Mega Drive Case | Mega Drive PAL / Genesis, Mega Drive japonesa, Master System, 32X PAL, EA, Accolade, Codemasters e J-Cart |
| Universal Game Case | SNES PAL, Super Famicom, SNES EUA, NES, N64, Famicom Nintendo e Bandai, Atari 2600, Atari 7800, M Network, Philips Videopac e Mega Drive |
| DVD Case | Disco de 120 mm, caixa convencional de 14 mm |
| CD Case | Disco de 120 mm, caixa Jewel Case |
| Double CD Case | Dois discos e tabuleiro articulado |
| Double CD Case · Fatbox | Caixa grossa com dois encaixes, duas lombadas e duas metades que abrem separadamente |
| VHS Case | Cassete VHS numa caixa rígida |

## Cassetes

Na caixa de K7, escolhe **Cassete áudio** no selector inferior. Podes importar uma imagem diferente para cada lado, definir a cor da cassete e exportar as etiquetas. A K7 é colocada de modo a manter o título visível à esquerda da aba.

Na VHS, o editor permite personalizar a etiqueta frontal e a da lombada. A capa exterior é independente das etiquetas da cassete.

| Cassete áudio | Cassete VHS |
| --- | --- |
| ![Editor do lado A da K7](imagens/audio.png) | ![Editor da cassete VHS](imagens/vhs.png) |

## CD, DVD e Fatbox

Para cada disco, carrega uma imagem, enquadra-a e guarda-a. O programa faz o recorte circular com a abertura central. Em **Interiores**, a caixa permite escolher uma cor de plástico ou activar **Transparente**, e carregar individualmente a frente, o verso, a lombada e o manual / folheto. Se usares uma imagem para a capa completa, a ordem é verso, lombada e frente.

Na caixa grossa, podes ainda carregar a **Lombada 2** e o **Folheto 2**. Para uma capa completa da Fatbox, a zona entre o verso e a frente deve conter as duas lombadas com o espaço central. Se carregares apenas uma lombada no editor, essa imagem será aplicada nos dois lados até escolheres uma segunda. A opção **Deixar este encaixe vazio** permite usar a caixa dupla com um só disco.

![Duas lombadas da Fatbox com a faixa central preta](imagens/fatbox-lombadas.png)

![DVD com disco e folheto](imagens/dvd.png)

## Caixas transparentes e capas interiores

Nas caixas DVD, CD, CD duplo (incluindo Fatbox) e VHS, abre **Interiores** e activa **Transparente** na secção **Plástico da caixa**. Também os apoios, incluindo o suporte dos discos, ficam transparentes.

Em **Capa interior**, carrega a imagem completa na ordem **esquerda, lombada, direita**, ou escolhe separadamente as três zonas. A Fatbox aceita ainda uma segunda capa interior completa para a outra metade. O manual / folheto continua a ser uma imagem independente.

![CD transparente com a capa interior visível por baixo do suporte do disco](imagens/cd-transparente.jpg)

Selecciona **Aplicar à caixa** para veres o resultado. Retira o disco ou a cassete se quiseres ver toda a capa interior. Ao escolher uma cor opaca, as capas interiores ficam guardadas e voltam a aparecer quando activares a transparência.

## Cartuchos de jogos

Os modelos da versão 1.1 continuam disponíveis.

- A Mega Drive japonesa, a 32X PAL e a Master System usam o molde normal de Mega Drive. Os cartuchos Codemasters e J-Cart usam a mesma caixa.
- Nas caixas de K7 com cartuchos Game Gear, o título deve ficar na zona visível à esquerda da aba.
- A Famicom Nintendo e a Famicom Bandai permitem escolher a cor do plástico.
- O apoio em esponja branca dos modelos Atari e Videopac pode ser activado ou retirado.
- Nos modelos compatíveis, usa a etiqueta de topo ou dobra parte da etiqueta frontal sobre o topo.
- Para as caixas de Mega Drive e Universal, abre **Interiores** e selecciona **Manual** para carregar ou substituir o manual.

## Exportação e funcionamento

| Opção | Resultado |
| --- | --- |
| Vista actual | Caixa ou colecção com o ângulo e zoom escolhidos |
| 3 perspectivas | Frente, lombada e verso |
| Lombadas unidas | Arte das lombadas contíguas (quando disponível) |
| ↓ PNG no editor | Cartucho, cassete ou disco em 2048 × 2048 px com fundo transparente |
| Etiqueta PNG | Etiqueta seleccionada da cassete ou impressão circular do disco |

Usa **Shift** e arrasta para deslocar a imagem quando está ampliada. A tecla **0** repõe o zoom. **Esc** fecha o painel aberto.

As imagens são processadas no teu dispositivo. Cada tipo de caixa mantém a sua colecção durante a sessão. Exporta os resultados antes de recarregar ou fechar o separador.

Os moldes são aproximações visuais baseadas em caixas e cassetes reais. As proporções das etiquetas servem para a pré-visualização. Para imprimir ou fabricar uma peça, mede sempre o suporte físico.

## Ficheiros do projecto

O ficheiro `index.html` contém os recursos e o código da aplicação. Funciona isoladamente ou na raiz de um alojamento estático como GitHub Pages. A pasta `imagens` contém apenas capturas deste guia. Não há dependências a instalar. O ficheiro ROADMAP.md regista as melhorias previstas para versões futuras.
