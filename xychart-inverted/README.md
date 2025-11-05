# XY Chart Inverted Plugin

Este é um plugin de visualização para Grafana baseado no plugin XY Chart oficial, com os eixos invertidos.

## Características

- **Eixo X Vertical**: O eixo X é exibido verticalmente (à esquerda do gráfico)
- **Eixo Y Horizontal**: O eixo Y é exibido horizontalmente (na parte inferior do gráfico)
- **Mesmas funcionalidades**: Mantém todas as funcionalidades do plugin XY Chart original, incluindo:
  - Scatter plots
  - Line charts
  - Bubble charts
  - Mapeamento automático e manual de séries
  - Customização de cores, tamanhos e formas de pontos
  - Tooltips interativos
  - Legendas configuráveis

## Modificações em relação ao XY Chart original

### Inversão dos eixos (scatter.ts)

1. **Eixo X**:
   - Orientação: `Horizontal` → `Vertical`
   - Direção: `Right` → `Up`
   - Posicionamento: `Bottom` → `Left`

2. **Eixo Y**:
   - Orientação: `Vertical` → `Horizontal`
   - Direção: `Up` → `Right`
   - Posicionamento: `Left` → `Bottom`

## Instalação

1. Copie a pasta `xychart-inverted` para o diretório de plugins do Grafana:
   ```bash
   cp -r xychart-inverted /var/lib/grafana/plugins/
   ```

2. Reinicie o Grafana:
   ```bash
   systemctl restart grafana-server
   ```

3. O plugin estará disponível como "XY Chart Inverted" na lista de visualizações.

## Uso

Use este plugin da mesma forma que o XY Chart original. A única diferença é a orientação dos eixos:
- Configure o campo X (será exibido verticalmente)
- Configure o campo Y (será exibido horizontalmente)

## Código-fonte

Baseado no plugin XY Chart do Grafana:
https://github.com/grafana/grafana/tree/main/public/app/plugins/panel/xychart

## Licença

Mesmo que o Grafana original (Apache License 2.0)
