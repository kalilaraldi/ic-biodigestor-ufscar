# IC Biodigestor UFSCar

Modelagem computacional da codigestão anaeróbia de resíduos alimentares (RA) e poda na proporção de 80:20 em sólidos voláteis (SV), desenvolvida no contexto da iniciação científica de Kalil Assalim Araldi (UFSCar, 2026), sob orientação de Paula Rúbia Ferreira Rosa.

## Reproduzir os cálculos

Abra `modelagem_80_20.ipynb` no Jupyter ou Google Colab e execute as células em ordem. Dependências: Python 3, NumPy, Pandas e Matplotlib (veja `requirements.txt`). O notebook gera tabelas CSV e figuras PNG/PDF em pastas locais; não depende de planilhas externas para executar os cálculos atuais.

## Resultados do sistema-base

- RA: 142 kg/d; poda: 8,24 kg/d; carga total: 32,35 kg SV/d.
- TRH: 40 dias; volume útil: 20,74 m³; volume total: 51,84 m³; COV: 1,56 kg SV/(m³·d).
- Potenciais equivalentes de metano C1–C4: 2,65; 7,74; 3,05; 3,89 m³/d.
- CAPEX preliminar: US$ 219.156,86; OPEX anual parcial: US$ 26.954,12.
- Mão de obra: 2 h/d × 360 d/ano × US$ 18,473/h = US$ 13.300,56/ano. Mantidas as demais parcelas, 8.760 h/ano resultariam em OPEX de US$ 175.477,04/ano; a revisão reduz essa estimativa em 84,64%.

## Escopo e limitações

Os rendimentos de batelada são utilizados em projeções equivalentes, sem validação experimental em CSTR. As bases volumétricas não foram integralmente harmonizadas. A dedicação de mão de obra é uma hipótese baseada no estudo BOKU University (2003), não uma jornada medida na UFSCar; o custo por hora de planta não foi validado como custo por hora de trabalho. Campani (2025) estimou OPEX global em 10% do CAPEX, e não uma jornada de operador. O OPEX não contempla integralmente utilidades e pré-tratamentos. Os dados experimentais locais são resultados informados pelo grupo, não um conjunto de dados brutos publicado.

## Referências principais

- Borth et al. (2021). DOI: 10.1007/s10163-021-01270-z.
- Zhang et al. (2022, 2023). DOI: 10.1016/j.biortech.2022.127684; 10.1016/j.watres.2023.120457.
- Saldanha (2026). Relatório final de iniciação científica, UFSCar (não publicado).
- Campani, G. P. (2025). Avaliação da viabilidade técnico-econômica e térmica de um sistema de cogeração a biogás com base em dados experimentais em escala laboratorial. Trabalho de Graduação, UFSCar.
- BOKU University (2003). [Monitoring of agricultural biogas plants in Upper Austria](https://forschung.boku.ac.at/en/projects/4277).
- Myers et al. (2023). DOI: 10.3390/en16114315.

Não estão incluídos PDFs de terceiros nem dados experimentais brutos não autorizados.
