# Amigo Chocolate - midia

Videos e imagens do site Amigo Chocolate (Google Apps Script), servidos pelo GitHub Pages.

O site procura estes arquivos sozinho. Se um existir, ele e usado; se nao, usa a alternativa.

- video/fundo-mobile.mp4 (720x1280) e video/fundo-desktop.mp4 (1920x1080): fundo em loop. Sem eles: img/poster-*.jpg
- video/intro-mobile.mp4 e video/intro-desktop.mp4: abertura, toca uma vez. Sem eles: pula direto para o fundo
- video/caixa.mp4 (vertical 9:16, cerca de 4 s, cartao em branco no fim): abertura da caixa pre-renderizada. Sem ele: caixa 3D em tempo real
- img/bombom_01.webp ate img/bombom_04.webp (fundo transparente): bombons das bordas. Sem eles: bombons desenhados

Para trocar os videos de fundo, edite fontes.txt e a Action Preparar videos baixa e comprime de novo.
