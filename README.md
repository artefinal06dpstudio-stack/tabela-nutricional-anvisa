# Gerador de Tabelas Nutricionais

Gerador de tabelas nutricionais ANVISA e FDA para embalagens flexíveis, em um único arquivo HTML — abre no navegador, sem instalar nada.

## O que faz

- **ANVISA (RDC 429/2020 e IN 75/2020):** modelos vertical padrão, reduzido, horizontal em 2 colunas e linear, com formatação padrão (título 10 pt, corpo 8 pt, rodapé 6 pt) e reduzida (título 8 pt, corpo 6 pt).
- **FDA (21 CFR 101.9):** standard, tabular, simplificado e linear.
- **Editor:** porções por embalagem, porção e medida caseira, valores por 100 g/ml e por porção, cálculo de %VD, adição e remoção de nutrientes, minerais e vitaminas, linha livre, negrito e recuo.
- **Importar por foto com OCR local:** lê a tabela de uma foto no próprio navegador, sem internet, mostra o texto reconhecido para conferir e corrigir antes de aplicar.
- **Cálculo de porção e %VD** a partir da coluna de 100 g/ml, e cálculo da **lupa ALTO EM**.
- **Compactação para a área disponível:** informe largura e altura em mm e use “Compactar para caber” ou “Menor área” — o gerador ajusta formatação reduzida, fonte estreita, entrelinha, espaçamento das letras, achatamento e troca de modelo, travando nos mínimos da norma e avisando quando não cabe sem violar a regra. Também há controles manuais de fonte, entrelinha, espaçamento e achatamento.
- **Exportação em mm reais para o CorelDRAW:** SVG e PDF com texto editável, filetes preenchidos e PDF em preto CMYK K100. Salva e abre os dados em JSON.

## Como usar

1. Abra `index.html` no navegador.
2. Escolha o país (BR ou EUA), preencha as porções, a porção e os valores — ou importe por foto.
3. Informe a largura e a altura disponíveis em mm e clique em “Compactar para caber”.
4. Confira a prévia e os avisos, exporte o SVG ou o PDF e importe no CorelDRAW.

## Atenção

As regras de rotulagem mudam e a tabela pronta para o clichê deve ser validada com o responsável técnico do produto antes da gravação. Os valores calculados (porção, %VD e lupa) são estimativas a partir dos valores digitados — confira arredondamentos e quantidades.
