# FAQ e solução de problemas

## Não encontro o Restaure na Caixa de Ferramentas

Na Caixa de Ferramentas de Processamento (`Ctrl+Alt+T`), procure o provedor **Restaure** e abra o grupo **Regularização Ambiental**: as ferramentas ficam dentro dele. Se o provedor não aparecer, confirme que o plugin está instalado e ativado em **Complementos → Gerenciar e Instalar Complementos** e que o provedor de **Processamento** está habilitado.

## Não encontro o plugin Restaure no gerenciador de complementos

O plugin está marcado como experimental. Em **Complementos → Gerenciar e Instalar Complementos**, abra a aba **Configurações** e marque **Mostrar também plugins experimentais**. Depois, procure por **Restaure** de novo.

## A ferramenta pede internet. É normal?

Sim. Na primeira execução de algumas ferramentas (como o [[Gerador de APP]]) pode ser necessária conexão para obter recursos auxiliares que ainda não estejam disponíveis localmente. No Gerador de APP, por exemplo, a tabela de módulos fiscais do INCRA é baixada na primeira execução e guardada em cache.

## O Gerador de APP deu erro de município não encontrado

A camada de lotes precisa ter um campo de texto com o nome do município, escrito igual ao da tabela do INCRA. Confira a grafia. Se a tabela do INCRA baixada estiver desatualizada, escolha o seu próprio arquivo (PDF do INCRA ou CSV) no campo "Tabela de módulos fiscais" da ferramenta.

## Como diferencio rios e lagos na hidrografia em polígono do Gerador de APP?

Crie na camada uma coluna de texto e preencha cada polígono com `rio` ou `lago`. Depois, escolha essa coluna em "Campo delimitador de hidrografia". Sem esse campo, todos os polígonos são tratados como rio.

## Quais requisitos minhas camadas precisam atender?

Devem estar em **sistema de coordenadas projetado, com unidades em metros**, e cobrir toda a área de estudo. Confira também a estrutura e os atributos exigidos por cada ferramenta ([[Gerador de Nascentes]], [[Gerador de APP]]).

## Todos os pontos de "suspeitas" são erros?

Não necessariamente. Extremidades desconectadas podem ser nascentes reais ou resultar de erros de digitalização, linhas incompletas ou rios cortados. Revise a camada de suspeitas manualmente.

## Posso usar o resultado direto em um processo oficial?

Não sem conferência. As ferramentas são de apoio técnico: valide os dados, os parâmetros e a legislação vigente. Veja [[Legislação e avisos]].

## Encontrei um erro ou tenho uma sugestão

Abra uma *issue* no repositório (veja [[Como contribuir]]).

## Quero treinamento para minha equipe

Veja [[Contato e treinamentos]].
