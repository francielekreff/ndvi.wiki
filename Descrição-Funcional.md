Esta página apresenta a descrição funcional do projeto.

O diagrama abaixo apresenta as etapas a serem realizadas:

```mermaid
graph TD;
    Início-->Localizar_imagens_de_satélite;
    Localizar_imagens_de_satélite-->Imagens_gratuitas;
    Localizar_imagens_de_satélite-->Imagens_pagas;
    Imagens_pagas-->Buscar_outra_imagem;
    Buscar_outra_imagem-->Imagens_gratuitas;
    Imagens_gratuitas-->Fazer_o_download;
    Fazer_o_download-->Identificar_técnicas_de_DSP;
    Identificar_técnicas_de_DSP-->Definir_melhor_técnica;
    Definir_melhor_técnica-->Aplicar_técnica;
    Aplicar_técnica-->Finalizar;
```
Durante as pesquisas para o desenvolvimento do projeto foi verificado que a técnica mais adequada para aplicação era o [NDVI](https://github.com/francielekreff/ndvi/wiki/NDVI).
