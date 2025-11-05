# Guia de Instalação e Uso - XY Chart Inverted Plugin

## Visão Geral

O **XY Chart Inverted** é um plugin de visualização para Grafana que inverte os eixos do gráfico XY padrão. Neste plugin:

- **Eixo X** é exibido **verticalmente** (à esquerda)
- **Eixo Y** é exibido **horizontalmente** (na parte inferior)

Todas as funcionalidades do plugin XY Chart original foram mantidas, incluindo scatter plots, line charts, bubble charts, customização de cores, tamanhos, formas de pontos, tooltips e legendas.

## Estrutura do Plugin

O plugin contém os seguintes arquivos principais:

```
xychart-inverted/
├── plugin.json              # Metadados do plugin
├── module.tsx               # Ponto de entrada do plugin
├── XYChartPanel.tsx         # Componente principal do painel
├── scatter.ts               # Lógica de renderização (MODIFICADO)
├── SeriesEditor.tsx         # Editor de séries
├── XYChartTooltip.tsx       # Componente de tooltip
├── config.ts                # Configurações
├── utils.ts                 # Funções utilitárias
├── types2.ts                # Definições de tipos
├── migrations.ts            # Lógica de migração
├── panelcfg.gen.ts          # Configuração gerada
├── img/                     # Ícones do plugin
└── README.md                # Documentação
```

## Modificações Realizadas

### 1. plugin.json
- **ID**: Alterado de `xychart` para `xychart-inverted`
- **Nome**: Alterado para "XY Chart Inverted"
- **Descrição**: Atualizada para mencionar a inversão dos eixos

### 2. scatter.ts (Arquivo principal modificado)

#### Eixo X (agora vertical):
```typescript
builder.addScale({
  scaleKey: 'x',
  orientation: ScaleOrientation.Vertical,    // Era: Horizontal
  direction: ScaleDirection.Up,              // Era: Right
  // ...
});

builder.addAxis({
  scaleKey: 'x',
  placement: AxisPlacement.Left,             // Era: Bottom
  // ...
});
```

#### Eixo Y (agora horizontal):
```typescript
builder.addScale({
  scaleKey,
  orientation: ScaleOrientation.Horizontal,  // Era: Vertical
  direction: ScaleDirection.Right,           // Era: Up
  // ...
});

builder.addAxis({
  scaleKey,
  placement: AxisPlacement.Bottom,           // Era: Left
  // ...
});
```

## Instalação

### Opção 1: Instalação Manual

1. **Extraia o arquivo do plugin**:
   ```bash
   tar -xzf xychart-inverted-plugin.tar.gz
   ```

2. **Copie para o diretório de plugins do Grafana**:
   ```bash
   sudo cp -r xychart-inverted /var/lib/grafana/plugins/
   ```
   
   *Nota: O caminho pode variar dependendo da sua instalação. Caminhos comuns:*
   - Linux: `/var/lib/grafana/plugins/`
   - Docker: `/var/lib/grafana/plugins/` (dentro do container)
   - Windows: `C:\Program Files\GrafanaLabs\grafana\data\plugins\`
   - macOS: `/usr/local/var/lib/grafana/plugins/`

3. **Ajuste as permissões** (se necessário):
   ```bash
   sudo chown -R grafana:grafana /var/lib/grafana/plugins/xychart-inverted
   ```

4. **Configure o Grafana para permitir plugins não assinados** (se necessário):
   
   Edite o arquivo de configuração do Grafana (`/etc/grafana/grafana.ini` ou `/usr/local/etc/grafana/grafana.ini`):
   
   ```ini
   [plugins]
   allow_loading_unsigned_plugins = xychart-inverted
   ```

5. **Reinicie o Grafana**:
   ```bash
   sudo systemctl restart grafana-server
   ```
   
   Ou, se estiver usando Docker:
   ```bash
   docker restart grafana
   ```

### Opção 2: Instalação via Docker

Se você estiver executando o Grafana em Docker, monte o plugin como um volume:

```bash
docker run -d \
  -p 3000:3000 \
  -v $(pwd)/xychart-inverted:/var/lib/grafana/plugins/xychart-inverted \
  -e "GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS=xychart-inverted" \
  --name=grafana \
  grafana/grafana:latest
```

## Verificação da Instalação

1. Acesse o Grafana (geralmente em `http://localhost:3000`)
2. Faça login (usuário padrão: `admin`, senha: `admin`)
3. Vá para **Configuration** → **Plugins**
4. Procure por "XY Chart Inverted" na lista de plugins
5. Se aparecer, a instalação foi bem-sucedida!

## Uso do Plugin

### Criando um Painel com XY Chart Inverted

1. **Crie ou edite um dashboard**
2. **Adicione um novo painel**
3. **Selecione "XY Chart Inverted" como tipo de visualização**
4. **Configure os dados**:
   - Selecione sua fonte de dados
   - Configure a query para retornar os dados desejados
   
5. **Configure os eixos**:
   - **Campo X**: Será exibido verticalmente (à esquerda)
   - **Campo Y**: Será exibido horizontalmente (embaixo)
   
6. **Customize a visualização**:
   - Escolha entre mapeamento automático ou manual de séries
   - Ajuste cores, tamanhos e formas dos pontos
   - Configure tooltips e legendas
   - Habilite/desabilite linhas conectando os pontos

### Exemplo de Configuração

Para visualizar a relação entre temperatura e pressão com os eixos invertidos:

1. **Query**: Retorne dados com campos `temperature` e `pressure`
2. **Mapeamento**:
   - X: `temperature` (será vertical)
   - Y: `pressure` (será horizontal)
3. **Customização**:
   - Forma do ponto: Círculo
   - Tamanho: 5
   - Cor: Azul
   - Mostrar linha: Sim

## Diferenças em Relação ao XY Chart Original

| Aspecto | XY Chart Original | XY Chart Inverted |
|---------|-------------------|-------------------|
| Eixo X | Horizontal (embaixo) | **Vertical (esquerda)** |
| Eixo Y | Vertical (esquerda) | **Horizontal (embaixo)** |
| Funcionalidades | Todas disponíveis | Todas mantidas |
| Configuração | Padrão | Padrão |

## Troubleshooting

### Plugin não aparece na lista

1. Verifique se o plugin está no diretório correto
2. Verifique as permissões do diretório
3. Verifique os logs do Grafana: `sudo journalctl -u grafana-server -f`
4. Certifique-se de que plugins não assinados estão permitidos

### Erro "Plugin not signed"

Adicione o plugin à lista de plugins não assinados permitidos no `grafana.ini`:

```ini
[plugins]
allow_loading_unsigned_plugins = xychart-inverted
```

### Plugin carrega mas não renderiza

1. Verifique o console do navegador (F12) para erros JavaScript
2. Verifique se todas as dependências estão presentes
3. Verifique se os dados estão no formato correto

## Desenvolvimento e Customização

Se você deseja modificar ainda mais o plugin:

1. Os arquivos TypeScript/TSX contêm a lógica do plugin
2. O arquivo principal de renderização é `scatter.ts`
3. Para compilar (requer ambiente de desenvolvimento Grafana):
   ```bash
   npm install
   npm run build
   ```

## Suporte

Para problemas ou dúvidas:
- Consulte a documentação oficial do Grafana sobre plugins
- Revise o código-fonte do plugin XY Chart original: https://github.com/grafana/grafana/tree/main/public/app/plugins/panel/xychart

## Licença

Este plugin é baseado no código do Grafana e mantém a mesma licença: Apache License 2.0
