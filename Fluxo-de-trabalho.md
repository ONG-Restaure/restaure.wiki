# Fluxo de trabalho

As ferramentas do Restaure podem ser usadas de forma independente, mas se complementam. A ordem sugerida é:

1. **Prepare e valide a hidrografia** — linhas, lagos e área de abrangência.
2. **Execute o [[Gerador de Nascentes]]** e revise as camadas de nascentes, suspeitas e fozes.
3. **Use a camada de nascentes validada** junto com lotes, hidrografia e raster de classes no [[Gerador de APP]].
4. **Confira os resultados e a legislação aplicável** antes de utilizá-los em produtos técnicos ou processos oficiais (veja [[Legislação e avisos]]).

## Esquema

```
Hidrografia (linhas, lagos, abrangência)
        │
        ▼
Gerador de Nascentes ──► nascentes, suspeitas, possíveis fozes
        │                         (revisão manual)
        ▼
Gerador de APP  ◄── lotes + hidrografia + raster de classes + módulos fiscais
        │
        ▼
Camadas de APP e indicadores por lote ──► conferência técnica e legal
```