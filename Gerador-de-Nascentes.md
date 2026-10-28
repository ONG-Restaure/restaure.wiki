<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gerador de Nascentes</h1>
<p>Ferramenta que identifica automaticamente <strong>possíveis nascentes</strong> a partir de redes de drenagem. Analisa as extremidades das linhas hidrográficas e pode utilizar lagos, áreas de abrangência e modelos de elevação para apoiar a identificação de pontos que precisam de conferência.</p>
<p><strong>Localização:</strong> Caixa de Ferramentas → Restaure → Gerador de Nascentes</p>
<h2>Funcionalidades</h2>
<ul>
<li>Geração automática de pontos em extremidades desconectadas da rede de drenagem.</li>
<li>Identificação de possíveis falhas de conexão na hidrografia.</li>
<li>Consideração de lagos, lagoas e represas para evitar classificar determinadas conexões como nascentes.</li>
<li>Uso opcional de modelos digitais de elevação ou superfície para indicar possíveis fozes.</li>
<li>Geração de camadas separadas para nascentes, suspeitas de desconexão e possíveis fozes.</li>
</ul>
<h2>Dados de entrada</h2>

Dado | Obrigatório | Observação
-- | -- | --
Hidrografia em linhas | Sim | Rios e córregos.
Lagos, lagoas e represas | Opcional | Camada poligonal.
Área de abrangência | Opcional | Camada poligonal para limitar a área de análise.
MDE ou MDS | Opcional | Raster de elevação, usado quando o modo de análise com elevação é selecionado.


<p>Lembre-se dos requisitos gerais (veja [[Instalação e uso]]): camadas em sistema projetado, em metros.</p>
<h2>Resultados</h2>
<p>Camadas de pontos com:</p>
<ul>
<li>as <strong>nascentes</strong> identificadas;</li>
<li>as extremidades que podem indicar falhas de conexão (<strong>suspeitas</strong>);</li>
<li>quando aplicável, as <strong>possíveis fozes</strong> para revisão.</li>
</ul>
<h2>Observações</h2>
<p>As extremidades desconectadas da hidrografia <strong>nem sempre representam nascentes reais</strong>: também podem resultar de erros de digitalização, linhas incompletas ou rios cortados nos dados de entrada. Revise a camada de suspeitas e, quando utilizado, confira o resultado de possíveis fozes.</p>
<h2>Veja também</h2>
<ul>
<li>[[Gerador de APP]] — use a camada de nascentes validada como entrada.</li>
<li>[[Fluxo de trabalho]]</li>
<li>[[FAQ e solução de problemas]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>