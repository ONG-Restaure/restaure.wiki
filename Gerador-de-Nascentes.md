# Gerador de Nascentes

Ferramenta que identifica automaticamente **possíveis nascentes** a partir de redes de drenagem. Analisa as extremidades das linhas hidrográficas e pode utilizar lagos, áreas de abrangência e modelos de elevação para apoiar a identificação de pontos que precisam de conferência.

**Localização:** Caixa de Ferramentas → Restaure → Regularização Ambiental → Gerador de nascentes

## Funcionalidades

- Geração automática de pontos em extremidades desconectadas da rede de drenagem.
- Identificação de possíveis falhas de conexão na hidrografia.
- Consideração de lagos, lagoas e represas para evitar classificar determinadas conexões como nascentes.
- Uso opcional de modelos digitais de elevação ou superfície para indicar possíveis fozes.
- Geração de camadas separadas para nascentes, suspeitas de desconexão e possíveis fozes.

## Dados de entrada

| Dado | Obrigatório | Observação |
|---|---|---|
| Hidrografia em linhas | Sim | Rios e córregos. |
| Lagos, lagoas e represas | Opcional | Camada poligonal. |
| Área de abrangência | Opcional | Camada poligonal para limitar a área de análise. |
| MDE ou MDS | Opcional | Raster de elevação, usado quando o modo de análise com elevação é selecionado. |

Lembre-se dos requisitos gerais (veja [[Instalação e uso]]): camadas em sistema projetado, em metros.

## Resultados

Camadas de pontos com:

- as **nascentes** identificadas;
- as extremidades que podem indicar falhas de conexão (**suspeitas**);
- quando aplicável, as **possíveis fozes** para revisão.

## Observações

As extremidades desconectadas da hidrografia **nem sempre representam nascentes reais**: também podem resultar de erros de digitalização, linhas incompletas ou rios cortados nos dados de entrada. Revise a camada de suspeitas e, quando utilizado, confira o resultado de possíveis fozes.

## Veja também

- [[Gerador de APP]] — use a camada de nascentes validada como entrada.
- [[Fluxo de trabalho]]
- [[FAQ e solução de problemas]]
