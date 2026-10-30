# Gerador de APP

Algoritmo que auxilia na delimitação de **Áreas de Preservação Permanente (APP)** e na análise de classes ambientais por lote. Combina dados hidrográficos, limites dos lotes e um raster temático para produzir camadas geoespaciais e indicadores de apoio ao diagnóstico ambiental.

**Localização:** Caixa de Ferramentas → Restaure → Regularização Ambiental → Gerador de APP

## Funcionalidades

- Delimitação de APPs associadas a rios, lagos, lagoas e nascentes.
- Consideração de informações ambientais classificadas em raster.
- Cálculo de áreas e indicadores ambientais por lote e por APP.
- Identificação de informações relacionadas a módulos fiscais e à recomposição ambiental.
- Geração de camadas vetoriais para visualização e análise no QGIS.

## Dados de entrada

| Dado | Obrigatório | Observação |
|---|---|---|
| Camada de lotes rurais | Sim | Limites dos imóveis/lotes. Deve ter um campo de texto com o **nome do município**, escrito igual ao da tabela do INCRA. |
| Hidrografia em linhas | Sim | Rios e córregos. |
| Hidrografia em polígonos | Opcional | Rios, lagos e lagoas em polígono. Para diferenciá-los, informe o campo delimitador, cujos valores devem ser `rio` ou `lago`. |
| Camada de nascentes | Opcional | Quando disponível (pode ser gerada pelo [[Gerador de Nascentes]]). |
| Raster de classes ambientais | Sim | Raster temático usado na análise por classe. |
| Tabela de módulos fiscais do INCRA | Opcional | Se não for informada, o plugin baixa a tabela do INCRA na primeira execução e a guarda em cache. Também pode ser fornecida pelo usuário (PDF do INCRA ou CSV). |

> Na primeira execução pode ser necessária conexão com a internet para obter recursos auxiliares. Veja [[Instalação e uso]].

## Resultados

Camadas com informações ambientais por lote e por APP, incluindo áreas e indicadores derivados das classes temáticas. Uma camada adicional de **APP integral** pode ser gerada para visualização e comparação.

## Observações

Antes de utilizar os resultados em processos oficiais, confira os dados, os parâmetros e a legislação aplicável, inclusive as orientações do **Programa de Regularização Ambiental (PRA)** do estado. Veja [[Legislação e avisos]].

## Veja também

- [[Gerador de Nascentes]]
- [[Fluxo de trabalho]]
- [[FAQ e solução de problemas]]
