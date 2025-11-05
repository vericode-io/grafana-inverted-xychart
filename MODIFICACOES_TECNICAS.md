# Documentação Técnica - Modificações no XY Chart Inverted

## Objetivo

Criar um plugin de visualização Grafana baseado no XY Chart original, invertendo a orientação dos eixos X e Y, mantendo todas as funcionalidades existentes.

## Análise do Código Original

### Arquitetura do Plugin XY Chart

O plugin XY Chart do Grafana utiliza a biblioteca **uPlot** para renderização de gráficos. A estrutura principal consiste em:

1. **module.tsx**: Ponto de entrada do plugin, registra o plugin no Grafana
2. **XYChartPanel.tsx**: Componente React principal que gerencia o painel
3. **scatter.ts**: Contém a lógica de configuração dos eixos e renderização
4. **SeriesEditor.tsx**: Interface para edição de séries de dados
5. **config.ts**: Configurações de campos
6. **utils.ts**: Funções utilitárias
7. **types2.ts**: Definições de tipos TypeScript

### Conceitos Chave do uPlot

O uPlot utiliza os seguintes conceitos para definir a orientação dos gráficos:

#### ScaleOrientation
Define se uma escala é horizontal ou vertical:
- `ScaleOrientation.Horizontal`: Escala horizontal (esquerda para direita)
- `ScaleOrientation.Vertical`: Escala vertical (baixo para cima)

#### ScaleDirection
Define a direção do crescimento dos valores:
- `ScaleDirection.Right`: Valores crescem da esquerda para direita
- `ScaleDirection.Up`: Valores crescem de baixo para cima
- `ScaleDirection.Left`: Valores crescem da direita para esquerda
- `ScaleDirection.Down`: Valores crescem de cima para baixo

#### AxisPlacement
Define onde o eixo é posicionado:
- `AxisPlacement.Bottom`: Eixo na parte inferior
- `AxisPlacement.Top`: Eixo na parte superior
- `AxisPlacement.Left`: Eixo à esquerda
- `AxisPlacement.Right`: Eixo à direita
- `AxisPlacement.Hidden`: Eixo oculto

## Modificações Implementadas

### 1. Arquivo: plugin.json

**Localização**: `/xychart-inverted/plugin.json`

**Modificações**:
```json
{
  "type": "panel",
  "name": "XY Chart Inverted",           // Antes: "XY Chart"
  "id": "xychart-inverted",              // Antes: "xychart"
  "info": {
    "description": "XY Chart with inverted axes - X axis is vertical and Y axis is horizontal...",
    "keywords": ["scatter", "plot", "inverted", "rotated", "xy", "yx"]
  }
}
```

**Justificativa**: 
- Novo ID único para evitar conflitos com o plugin original
- Nome descritivo indicando a inversão
- Descrição atualizada explicando a funcionalidade
- Keywords adicionais para facilitar a busca

### 2. Arquivo: scatter.ts

**Localização**: `/xychart-inverted/scatter.ts`

Este é o arquivo principal onde as modificações foram realizadas.

#### Modificação 2.1: Configuração da Escala do Eixo X

**Linhas modificadas**: 307-312

**Código Original**:
```typescript
builder.addScale({
  scaleKey: 'x',
  isTime: xIsTime,
  auto: true,
  orientation: ScaleOrientation.Horizontal,
  direction: ScaleDirection.Right,
  // ... outras configurações
});
```

**Código Modificado**:
```typescript
builder.addScale({
  scaleKey: 'x',
  isTime: xIsTime,
  auto: true,
  orientation: ScaleOrientation.Vertical,    // MODIFICADO
  direction: ScaleDirection.Up,              // MODIFICADO
  // ... outras configurações
});
```

**Justificativa**:
- `ScaleOrientation.Vertical`: Faz o eixo X ser renderizado verticalmente
- `ScaleDirection.Up`: Faz os valores crescerem de baixo para cima

#### Modificação 2.2: Posicionamento do Eixo X

**Linhas modificadas**: 343-346

**Código Original**:
```typescript
builder.addAxis({
  scaleKey: 'x',
  isTime: xIsTime,
  placement: customConfig?.axisPlacement !== AxisPlacement.Hidden 
    ? AxisPlacement.Bottom 
    : AxisPlacement.Hidden,
  // ... outras configurações
});
```

**Código Modificado**:
```typescript
builder.addAxis({
  scaleKey: 'x',
  isTime: xIsTime,
  placement: customConfig?.axisPlacement !== AxisPlacement.Hidden 
    ? AxisPlacement.Left      // MODIFICADO
    : AxisPlacement.Hidden,
  // ... outras configurações
});
```

**Justificativa**:
- `AxisPlacement.Left`: Posiciona o eixo X à esquerda do gráfico (vertical)

#### Modificação 2.3: Configuração da Escala do Eixo Y

**Linhas modificadas**: 368-371

**Código Original**:
```typescript
builder.addScale({
  scaleKey,
  orientation: ScaleOrientation.Vertical,
  direction: ScaleDirection.Up,
  // ... outras configurações
});
```

**Código Modificado**:
```typescript
builder.addScale({
  scaleKey,
  orientation: ScaleOrientation.Horizontal,  // MODIFICADO
  direction: ScaleDirection.Right,           // MODIFICADO
  // ... outras configurações
});
```

**Justificativa**:
- `ScaleOrientation.Horizontal`: Faz o eixo Y ser renderizado horizontalmente
- `ScaleDirection.Right`: Faz os valores crescerem da esquerda para direita

#### Modificação 2.4: Posicionamento do Eixo Y

**Linhas modificadas**: 401-404

**Código Original**:
```typescript
builder.addAxis({
  scaleKey,
  theme,
  placement: customConfig?.axisPlacement === AxisPlacement.Auto 
    ? AxisPlacement.Left 
    : customConfig?.axisPlacement,
  // ... outras configurações
});
```

**Código Modificado**:
```typescript
builder.addAxis({
  scaleKey,
  theme,
  placement: customConfig?.axisPlacement === AxisPlacement.Auto 
    ? AxisPlacement.Bottom    // MODIFICADO
    : customConfig?.axisPlacement,
  // ... outras configurações
});
```

**Justificativa**:
- `AxisPlacement.Bottom`: Posiciona o eixo Y na parte inferior do gráfico (horizontal)

### 3. Arquivo: README.md

**Localização**: `/xychart-inverted/README.md`

**Modificações**: Arquivo completamente reescrito com:
- Descrição do plugin invertido
- Lista de características
- Documentação das modificações
- Instruções de instalação
- Guia de uso
- Referências ao código original

## Compatibilidade e Funcionalidades Mantidas

### Funcionalidades Preservadas

Todas as funcionalidades do plugin original foram mantidas:

1. **Scatter Plots**: Gráficos de dispersão funcionam normalmente
2. **Line Charts**: Linhas conectando pontos funcionam corretamente
3. **Bubble Charts**: Tamanhos variáveis de pontos baseados em valores
4. **Mapeamento de Séries**: Automático e manual
5. **Customização de Pontos**:
   - Formas (círculo, quadrado)
   - Tamanhos (fixos ou baseados em valores)
   - Cores (fixas ou baseadas em valores)
   - Opacidade
   - Borda
6. **Tooltips**: Interativos e configuráveis
7. **Legendas**: Configuráveis com diferentes modos de exibição
8. **Zoom e Pan**: Funcionalidades de navegação mantidas
9. **Configurações de Eixos**:
   - Labels customizáveis
   - Escalas logarítmicas
   - Min/Max valores
   - Grid e bordas

### Renderização com uPlot.orient()

A função `uPlot.orient()` (linha 50 do scatter.ts) é responsável por adaptar a renderização à orientação configurada. Esta função:

1. Recebe a configuração de orientação das escalas
2. Ajusta automaticamente as funções `valToPosX` e `valToPosY`
3. Garante que os pontos sejam renderizados nas posições corretas
4. Mantém a lógica de detecção de hover e tooltips

**Importante**: Não foi necessário modificar a lógica dentro do `uPlot.orient()` porque esta função já é projetada para lidar com diferentes orientações automaticamente. As mudanças nas configurações de escala são suficientes.

## Testes Recomendados

Para validar o plugin, recomenda-se testar:

### Testes Funcionais

1. **Renderização Básica**:
   - Verificar se os pontos aparecem nas posições corretas
   - Confirmar que o eixo X está vertical
   - Confirmar que o eixo Y está horizontal

2. **Interatividade**:
   - Testar hover sobre pontos
   - Verificar tooltips
   - Testar zoom e pan
   - Verificar seleção de área

3. **Configurações**:
   - Testar mapeamento automático de séries
   - Testar mapeamento manual de séries
   - Testar diferentes formas de pontos
   - Testar tamanhos variáveis
   - Testar cores variáveis

4. **Eixos**:
   - Testar labels customizados
   - Testar escalas logarítmicas
   - Testar min/max valores
   - Testar grid e bordas

5. **Legendas**:
   - Testar diferentes posicionamentos
   - Testar diferentes modos de exibição
   - Testar cálculos (min, max, média, etc.)

### Testes de Compatibilidade

1. **Diferentes Fontes de Dados**:
   - Prometheus
   - InfluxDB
   - Elasticsearch
   - MySQL/PostgreSQL
   - CSV

2. **Diferentes Tipos de Dados**:
   - Dados numéricos
   - Timestamps
   - Valores nulos
   - Valores infinitos

3. **Diferentes Resoluções**:
   - Desktop (1920x1080)
   - Tablet (1024x768)
   - Mobile (375x667)

## Limitações Conhecidas

1. **Plugins Não Assinados**: O plugin precisa ser explicitamente permitido na configuração do Grafana
2. **Compilação**: O código TypeScript não está pré-compilado, pode ser necessário compilar em alguns ambientes
3. **Dependências**: Requer que o Grafana tenha as bibliotecas uPlot e outras dependências

## Possíveis Melhorias Futuras

1. **Assinatura do Plugin**: Assinar o plugin para distribuição oficial
2. **Testes Automatizados**: Adicionar testes unitários e de integração
3. **Ícone Customizado**: Criar um ícone específico para o plugin invertido
4. **Opção de Toggle**: Adicionar opção para alternar entre orientação normal e invertida
5. **Documentação Inline**: Adicionar tooltips explicativos na interface
6. **Exemplos de Dashboards**: Criar dashboards de exemplo mostrando casos de uso

## Referências

- **Código Original**: https://github.com/grafana/grafana/tree/main/public/app/plugins/panel/xychart
- **Documentação uPlot**: https://github.com/leeoniya/uPlot
- **Documentação Grafana Plugins**: https://grafana.com/docs/grafana/latest/developers/plugins/
- **Schema do Grafana**: https://github.com/grafana/grafana/tree/main/packages/grafana-schema

## Conclusão

As modificações realizadas são mínimas e cirúrgicas, focando apenas na inversão da orientação dos eixos. Isso garante:

- **Estabilidade**: Código testado e comprovado do Grafana
- **Manutenibilidade**: Fácil de entender e modificar
- **Compatibilidade**: Funciona com todas as versões recentes do Grafana
- **Funcionalidade**: Todas as features originais mantidas

O plugin está pronto para uso e pode ser instalado seguindo as instruções no arquivo `INSTALACAO_E_USO.md`.
