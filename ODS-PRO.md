# ODS PRO

Ferramenta para processamento de dados de projetos de georreferenciamento, baseada no **Manual Técnico para Georreferenciamento de Imóveis Rurais (MTGIR)** atualizado do INCRA. Automatiza a criação da planilha ODS do SIGEF, integrando-se diretamente ao QGIS e utilizando macros para preencher a planilha com os dados extraídos das camadas de vértice, limite e parcela.

**Localização:** Caixa de Ferramentas → Restaure → Georreferenciamento → ODS PRO

> Requer **LibreOffice**.

## Funcionalidades

- Seleção de lotes para gerar as ODS em grande volume.
- Denominação da ODS no padrão SIGEF.
- Definição de partes em lotes multiparte.
- Correção de altitudes já contidas no SIGEF, de lotes confrontantes.

## Como usar

Após elaborar a base contendo vértice(s), limite(s) e parcela(s), abra o ODS PRO para gerar as ODS.

**Lote a lote**: gera a ODS apenas do lote selecionado.

1. Selecione o modo de geração **Lote a lote**.
2. As camadas parcela, limite e vértice são selecionadas automaticamente.
3. Gere o lote com base nessas seleções.

<img width="602" height="439" alt="Janela do ODS PRO" src="https://github.com/user-attachments/assets/d5f0eb55-b15c-47df-ae30-b7e50626fb5d" />

**Em Lote**: gera as ODS de todos os lotes do projeto de forma automática.

- Após a criação do primeiro lote, o sistema assume o controle e gera as demais ODS.
- Parcela, limites e vértices são identificados e selecionados automaticamente em sequência, conforme a numeração dos lotes.

Esse processo simplifica a geração de múltiplos lotes, economizando tempo e reduzindo a possibilidade de erros na seleção e na denominação manual.

## Parâmetros

| Parâmetro | Obrigatório | Observação |
|---|---|---|
| Modo de geração | Sim | **Lote a lote** (apenas a parcela selecionada) ou **Em lote** (todas as parcelas, a partir da selecionada). |
| Camada Parcela | Sim | Camada `parcela` do GeoDataBase. |
| Camada Vértice | Sim | Camada `vertice` do GeoDataBase. |
| Camada Limite | Sim | Camada `limite` do GeoDataBase. |
| Casas decimais das coordenadas | Sim | Valor padrão: 3. |
| Casas decimais das precisões e altitude | Sim | Valor padrão: 2. |
| Código do técnico executante (exceção) | Opcional | Exemplo: `ALS` (vale se o código do vértice contém este texto). A altitude dos vértices com esse código é preenchida com 2 casas decimais; vértices de outros códigos usam a cota Z da camada vértice, com todas as casas decimais. Vazio = desativado. Serve para manter os vértices de certificações vizinhas com as casas decimais conforme constam no SIGEF: há certificações com três casas decimais e, uma vez aprovadas no sistema, devem ser seguidas como estão. |
| Verificar preenchimento de cota Z | Opcional | Verifica se a cota Z dos vértices está preenchida. |
| Selecionar próxima parcela | Opcional | Apenas no modo Lote a lote. |
| Validar projeto completo | Opcional | Apenas no modo Lote a lote. Se desmarcado, valida apenas a parcela atual selecionada. |
| Pasta de saída das ODS | Opcional | Cada ODS é salva conforme a coluna `denominacao` ("Denominação do Imóvel"), corrigida conforme as exigências do SIGEF. Se não for informada, as ODS são salvas em pasta temporária. |

## Dados de entrada: GeoDataBase

O modelo de dados (**GeoDataBase**) pode ser implementado em banco de dados GeoPackage, PostGIS ou até mesmo no formato Shapefile. Ele facilita a elaboração da base e se adapta às exigências do SIGEF para a geração de ODS. É composto pelas camadas `vertice`, `limite` e `parcela`, além de camadas auxiliares que armazenam o histórico dos georreferenciamentos executados anteriormente, facilitando consultas e geração de relatórios.

### Classe Vértice

É todo ponto onde a linha limítrofe do imóvel muda de direção ou onde existe interseção dessa linha com qualquer outra linha limítrofe de imóveis contíguos ou servidões de passagem (INCRA, 2022). Esse dado vem de campo ou de processamentos virtuais específicos, para os fins permitidos pelo MTGIR.

**Atributos da camada vertice**

| Item | Nome | Tipo | Domínio |
|:-:|---|---|---|
| 1 | `sigma_x` | REAL | - |
| 2 | `sigma_y` | REAL | - |
| 3 | `sigma_z` | REAL | - |
| 4 | `indice` | INT | - |
| 5 | `metodo_pos` | TEXT(4) | PG1, PG2, PG3, PG4, PG5, PG6, PG7, PG8, PG9, PT1, PT2, PT3, PT4, PT5, PT6, PT7, PT8, PA1, PA2, PS1, PS2, PS3, PS4 |
| 6 | `tipo_verti` | TEXT(4) | M, P, V |
| 7 | `vertice` | TEXT(12) | - |
| 8 | `qrcode` | TEXT(40) | - |

### Classe Limite

Os limites são linhas que definem as confrontações, seja pelo tipo de confrontação ou pelo próprio confrontante.

**Atributos da camada limite**

| Item | Nome | Tipo | Domínio |
|:-:|---|---|---|
| 1 | `tipo` | TEXT(4) | LA1, LA2, LA3, LA4, LA5, LA6, LA7, LN1, LN2, LN3, LN4, LN5, LN6 |
| 2 | `confrontan` | TEXT(254) | - |
| 3 | `cns` | TEXT(200) | - |
| 4 | `matricula` | TEXT(100) | - |
| 5 | `qrcode` | TEXT(40) | - |

### Classe Parcela

Representação planimétrica do imóvel levantado, em geometria do tipo polígono.

**Atributos da camada parcela**

| Item | Nome | Tipo | Domínio |
|:-:|---|---|---|
| 1 | `nome` | TEXT(254) | |
| 2 | `nat_serv` | INT | 1 - Particular; 2 - Contrato com Adm. Pública |
| 3 | `pessoa` | INT | 1 - Física; 2 - Jurídica |
| 4 | `cpf_cnpj` | TEXT(20) | - |
| 5 | `denominacao` | TEXT | - |
| 6 | `situacao` | INT | 1 - Imóvel Registrado; 2 - Área Titulada não Registrada; 3 - Área não Titulada |
| 7 | `natureza` | INT | 1 - Assentamento; 2 - Assentamento Parcela; 3 - Estrada; 4 - Ferrovia; 5 - Floresta Pública; 6 - Gleba Pública; 7 - Particular; 8 - Perímetro Urbano; 9 - Terra Indígena; 10 - Terreno de Marinha; 11 - Terreno Marginal; 12 - Território Quilombola; 13 - Unidade de Conservação |
| 8 | `sncr` | TEXT(20) | - |
| 9 | `matricula` | TEXT(50) | - |
| 10 | `cod_cartorio` | TEXT(30) | - |
| 11 | `data` | DATE | - |
| 12 | `qrcode` | TEXT(40) | - |
| 13 | `municipio` | TEXT | Municípios do Brasil (IBGE) |
| 14 | `uf` | TEXT | UFs (IBGE) |

### Camadas de histórico

As camadas `hist_vertice`, `hist_limite` e `hist_parcela` são úteis para armazenar os dados de georreferenciamento anteriores, mantendo o histórico de todos os trabalhos e possibilitando a consulta dos códigos anteriores, análises e relatórios de desempenho.

## Resultados

Planilhas ODS do SIGEF, uma por lote, salvas na pasta de saída escolhida e nomeadas conforme a denominação do imóvel, no padrão SIGEF.

## Desenvolvedores

| Desenvolvedor | LinkedIn |
|---|---|
| **Maik Rodrigues** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maikrodriguess/) |
| **Mychelle Novais** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mychelle-novais/) |

## Colaboradores

| Colaborador | LinkedIn |
|---|---|
| **Valdir Moura** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valdir-moura-181a7b14/) |
| **Ranieli dos Anjos** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ranieli-dos-anjos-de-souza-5a291b32) |
| **Leandro França** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/geoleandrofranca/) |
| **Carolina Potratz** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/carolina-potratz-giraldello) |
| **Fernanda Gessner** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernanda-guerra-086334449) |
| **Márcio Guerra** | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/m%C3%A1rcio-guerra-69b8833b3) |

## Veja também

- [[Instalação e uso]]
- [[FAQ e solução de problemas]]
- [[Legislação e avisos]]
