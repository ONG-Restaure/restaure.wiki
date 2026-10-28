<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gerador de APP</h1>
<p>Algoritmo que auxilia na delimitação de <strong>Áreas de Preservação Permanente (APP)</strong> e na análise de classes ambientais por lote. Combina dados hidrográficos, limites dos lotes e um raster temático para produzir camadas geoespaciais e indicadores de apoio ao diagnóstico ambiental.</p>
<p><strong>Localização:</strong> Caixa de Ferramentas → Restaure → Gerador de APP</p>
<h2>Funcionalidades</h2>
<ul>
<li>Delimitação de APPs associadas a rios, lagos, lagoas e nascentes.</li>
<li>Consideração de informações ambientais classificadas em raster.</li>
<li>Cálculo de áreas e indicadores ambientais por lote e por APP.</li>
<li>Identificação de informações relacionadas a módulos fiscais e à recomposição ambiental.</li>
<li>Geração de camadas vetoriais para visualização e análise no QGIS.</li>
</ul>
<h2>Dados de entrada</h2>

Dado | Obrigatório | Observação
-- | -- | --
Camada de lotes rurais | Sim | Limites dos imóveis/lotes.
Hidrografia em linhas | Sim | Rios e córregos.
Hidrografia em polígonos | Opcional | Lagos, lagoas e corpos d'água.
Camada de nascentes | Opcional | Quando disponível (pode ser gerada pelo [[Gerador de Nascentes]]).
Raster de classes ambientais | Sim | Raster temático usado na análise por classe.
Tabela de módulos fiscais do INCRA | Sim | Obtida pelo plugin ou fornecida pelo usuário.


<blockquote>
<p>Na primeira execução pode ser necessária conexão com a internet para obter recursos auxiliares. Veja [[Instalação e uso]].</p>
</blockquote>
<h2>Resultados</h2>
<p>Camadas com informações ambientais por lote e por APP, incluindo áreas e indicadores derivados das classes temáticas. Uma camada adicional de <strong>APP integral</strong> pode ser gerada para visualização e comparação.</p>
<h2>Observações</h2>
<p>Antes de utilizar os resultados em processos oficiais, confira os dados, os parâmetros e a legislação aplicável, inclusive as orientações do <strong>Programa de Regularização Ambiental (PRA)</strong> do estado. Veja [[Legislação e avisos]].</p>
<h2>Veja também</h2>
<ul>
<li>[[Gerador de Nascentes]]</li>
<li>[[Fluxo de trabalho]]</li>
<li>[[FAQ e solução de problemas]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>