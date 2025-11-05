# Análise do Plugin XY Chart do Grafana

## Estrutura de Arquivos Identificada

Baseado no repositório: https://github.com/grafana/grafana/tree/main/public/app/plugins/panel/xychart

### Arquivos Principais:

1. **README.md** - Documentação do plugin
2. **SeriesEditor.tsx** - Editor de séries de dados
3. **XYChartPanel.tsx** - Componente principal do painel
4. **XYChartTooltip.tsx** - Componente de tooltip
5. **config.ts** - Configurações do plugin
6. **migrations.test.ts** - Testes de migração
7. **migrations.ts** - Lógica de migração
8. **module.tsx** - Módulo principal do plugin (entry point)
9. **panelcfg.cue** - Configuração do painel
10. **panelcfg.gen.ts** - Configuração gerada
11. **plugin.json** - Metadados do plugin
12. **scatter.ts** - Lógica de renderização e configuração dos eixos (ARQUIVO CHAVE)
13. **utils.ts** - Funções utilitárias
14. **types2.ts** - Definições de tipos TypeScript

### Pasta:
- **img/** - Ícones e imagens do plugin

## Configuração dos Eixos (scatter.ts)

### Eixo X (Horizontal):
```typescript
builder.addScale({
  scaleKey: 'x',
  isTime: xIsTime,
  auto: true,
  orientation: ScaleOrientation.Horizontal,  // HORIZONTAL
  direction: ScaleDirection.Right,           // DA ESQUERDA PARA DIREITA
  // ... outras configurações
});

builder.addAxis({
  scaleKey: 'x',
  placement: AxisPlacement.Bottom,           // EMBAIXO
  // ... outras configurações
});
```

### Eixo Y (Vertical):
```typescript
builder.addScale({
  scaleKey,
  orientation: ScaleOrientation.Vertical,    // VERTICAL
  direction: ScaleDirection.Up,              // DE BAIXO PARA CIMA
  // ... outras configurações
});

builder.addAxis({
  scaleKey,
  placement: AxisPlacement.Left,             // À ESQUERDA
  // ... outras configurações
});
```

## Estratégia de Inversão

Para criar o plugin com eixos invertidos, precisamos:

1. **Inverter as orientações das escalas:**
   - Eixo X: `ScaleOrientation.Horizontal` → `ScaleOrientation.Vertical`
   - Eixo Y: `ScaleOrientation.Vertical` → `ScaleOrientation.Horizontal`

2. **Inverter as direções:**
   - Eixo X: `ScaleDirection.Right` → `ScaleDirection.Up`
   - Eixo Y: `ScaleDirection.Up` → `ScaleDirection.Right`

3. **Inverter os posicionamentos dos eixos:**
   - Eixo X: `AxisPlacement.Bottom` → `AxisPlacement.Left`
   - Eixo Y: `AxisPlacement.Left` → `AxisPlacement.Bottom`

4. **Ajustar a função `uPlot.orient()` no drawBubbles** para refletir a nova orientação

5. **Atualizar metadados do plugin:**
   - Nome: "XY Chart Inverted" ou "YX Chart"
   - ID: "xychart-inverted" ou "yxchart"
   - Descrição: Mencionar que os eixos são invertidos

## Próximos Passos:
1. Copiar todos os arquivos do plugin original
2. Renomear o plugin para "xychart-inverted"
3. Modificar scatter.ts com as inversões identificadas
4. Atualizar plugin.json com novos metadados
5. Atualizar module.tsx e outros arquivos com o novo nome
6. Testar o plugin
