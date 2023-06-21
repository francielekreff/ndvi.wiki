Nesta página será realizada a descrição funcional do projeto.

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
    Aplicar_técnica-->Resultado_satisfatório;
    Aplicar_técnica-->Resultado_insatisfatório
    Resultado_satisfatório-->Finalizar;
    Resultado_insatisfatório-->Definir_melhor_técnica;
```

