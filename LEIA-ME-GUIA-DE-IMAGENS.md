# GUIA DE EDIÇÃO DAS IMAGENS DO SITE
Este pacote foi comentado para facilitar a troca das imagens. O arquivo principal é `index.html`, mas o caminho mais seguro é substituir as imagens na pasta `wp-content/uploads/` mantendo o mesmo nome do arquivo.
## Mapa das imagens principais
- `wp-content/uploads/2022/12/Logo-Preto-NSRA-de-Fatima-RGB.png`
  - LOGO DO CABEÇALHO: troque este arquivo para mudar a logo principal no topo do site.
- `wp-content/uploads/2022/12/topo-pnsfbsb-3.png`
  - BANNER/TOPO PRINCIPAL: imagem grande do início do site. Troque para mudar o visual da primeira dobra.
- `wp-content/uploads/2025/04/Oa3jeiFUzQT5.jpg` | Tamanho atual: 1000 x 667 px
  - IMAGEM INSTITUCIONAL AZUL: usada como fundo/arte institucional. Troque para mudar o clima visual azul da página.
- `wp-content/uploads/2023/08/horarios-de-missas-pc-2.jpg` | Tamanho atual: 1520 x 462 px
  - HORÁRIOS DE MISSAS DESKTOP: faixa horizontal com horários. Troque esta imagem para atualizar os horários no computador.
- `wp-content/uploads/2023/01/horarios-de-missas-mobile-1.png` | Tamanho atual: 698 x 1000 px
  - HORÁRIOS DE MISSAS MOBILE: versão vertical/celular dos horários. Troque junto com a versão desktop.
- `wp-content/uploads/2022/12/banner-batismo-pc.png` | Tamanho atual: 470 x 220 px
  - CARD BATISMO: banner azul do sacramento Batismo.
- `wp-content/uploads/2022/12/banner-matrimonio-pc.png` | Tamanho atual: 470 x 220 px
  - CARD MATRIMÔNIO: banner dourado/amarelo do sacramento Matrimônio.
- `wp-content/uploads/2022/12/banner-dizimo-pc.png` | Tamanho atual: 470 x 220 px
  - CARD DÍZIMO: banner vermelho Seja um Dizimista.
- `wp-content/uploads/2023/08/Logo-branco-NSRA-de-Fatima-RGB.png`
  - LOGO BRANCA DO RODAPÉ: aparece no rodapé ou em fundo escuro.
- `wp-content/uploads/2022/11/rodape-santuario-pnsfbsb2.png` | Tamanho atual: 1520 x 462 px
  - IMAGEM DO RODAPÉ: fundo/arte do rodapé do santuário.
- `wp-content/uploads/2022/11/clericus-desenvolvedor-branco.png` | Tamanho atual: 180 x 37 px
  - LOGO DO DESENVOLVEDOR: aparece no rodapé. Troque ou remova se não quiser exibir.
- `wp-content/uploads/2024/07/6cd2HCbf3lMg.jpeg` | Tamanho atual: 404 x 424 px
  - ÍCONE/IMAGEM PEQUENA: provável imagem auxiliar/favicon. Troque apenas se souber onde aparece.
- `wp-content/uploads/2024/07/Favicon-PNSF-96x96.jpeg` | Tamanho atual: 96 x 96 px
  - FAVICON: ícone pequeno da aba do navegador.

## Onde mexer com menos risco
1. Para mudar uma imagem sem mexer no código, crie a nova imagem com o mesmo nome da antiga e substitua o arquivo na mesma pasta.
2. Para mudar o caminho no código, abra `index.html` e pesquise pelo nome do arquivo, por exemplo `banner-batismo-pc.png`.
3. As imagens de horários devem ser atualizadas em duas versões: desktop e celular.
4. Evite apagar arquivos de plugins, tema ou scripts. Mexa principalmente em `index.html` e `wp-content/uploads/`.

## Observação importante
Como este ZIP veio de uma captura de site WordPress, o código é mais pesado e menos limpo do que um site criado do zero. Para apresentar ao pároco, funciona como protótipo. Para manutenção futura, vale refazer em HTML/CSS limpo ou Next.js.
