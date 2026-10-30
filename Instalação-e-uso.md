# Instalação e uso

## Instalação

1. No QGIS, abra **Complementos → Gerenciar e Instalar Complementos**.
2. Procure por **Restaure** e clique em **Instalar**.
3. Se o plugin não aparecer, na aba **Configurações** marque **Mostrar também plugins experimentais**.

O plugin é distribuído pelo gerenciador de complementos do QGIS.

## Como usar

1. Abra a **Caixa de Ferramentas de Processamento** (`Ctrl+Alt+T`).
2. Localize o provedor **Restaure**, abra o grupo **Regularização Ambiental** e escolha a ferramenta desejada.
3. Selecione as camadas de entrada, ajuste os parâmetros e execute o algoritmo.

> Na primeira execução de algumas ferramentas (como o [[Gerador de APP]]) pode ser necessária conexão com a internet para obter recursos auxiliares que ainda não estejam disponíveis localmente.

## Requisitos gerais

- QGIS com o provedor de **Processamento** habilitado.
- Camadas em **sistema de coordenadas projetado**, com unidades em **metros**, cobrindo toda a área de estudo.
- Conferência prévia da estrutura dos dados e dos atributos exigidos por cada ferramenta.

Os dados de entrada específicos de cada ferramenta estão descritos em [[Gerador de Nascentes]] e [[Gerador de APP]].

## Próximos passos

- Veja a ordem sugerida de uso em [[Fluxo de trabalho]].
- Dúvidas comuns: [[FAQ e solução de problemas]].
