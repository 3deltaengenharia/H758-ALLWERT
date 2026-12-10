# H758 ALLWERT — 3Delta Engenharia

Visualizador 3D do projeto estrutural, com identificação de elementos IFC, medição e planos de corte X/Y/Z.

Modelo atualizado em 10/12/2026: H758-ALLWERT-EST-R00-AND005-EXEC(1).IFC.
O IFC foi compactado sem alteração de conteúdo em modelo.ifc.gz.
Leitura validada: 137 elementos, 3.328 triângulos, unidade original em centímetros e geometria convertida em metros pelo Web-IFC.

## Publicação

Publique todo o conteúdo desta pasta por GitHub Pages, na raiz da branch main. Mantenha a pasta vendor e todos os arquivos. O arquivo .nojekyll desativa o processamento Jekyll.

## Uso

- Arraste para girar o modelo; use a roda do mouse ou pinça para zoom.
- Clique ou toque em um elemento para identificar nome e tipo IFC.
- Medir: selecione dois pontos do modelo. Próximo a um vértice, a seleção ajusta o ponto ao vértice.
- Corte: escolha X, Y ou Z e ajuste o controle de posição. Z corresponde à altura do IFC. Inverter lado troca a parte preservada.

Todas as dependências estão incluídas em vendor, sem CDN. Requer servidor HTTP/HTTPS e navegador com WebGL 2; abrir index.html por duplo clique não funciona.

A renderização não pôde ser conferida no navegador remoto de teste, onde o WebGL estava indisponível. A leitura da geometria, identificação e escala foram verificadas separadamente.
