# Gestão de HUB

**Demonstração:** Aplicação web local, com persistência no navegador.

**Validações:** [GitHub Actions](https://github.com/pedrodenadai29/material-flow-management/actions)

## Visão geral

Aplicação web para acompanhar o fluxo interno de materiais, registrar divergências e monitorar indicadores operacionais do HUB.

## Como localizar uma divergência de fluxo?

1. Carregue a planilha XLSX e selecione o setor na visão diária. Localize o material e a operação do roteiro em que a diferença foi observada.
2. Registre a divergência e consulte os ajustes no histórico. Confira o mesmo recorte na visão acumulada para investigar recorrências.
3. O painel diário orienta a conferência do turno. O acumulado e a trilha de auditoria ajudam a explicar quando o saldo mudou.

**Para explorar o código** · [index.html](index.html)

## Demonstração visual

![Prévia real da aplicação](docs/demo-preview.jpg)

Painel diário da demonstração local com base vazia; os indicadores não representam dados de produção.

## Funcionalidades

- Painel diário e painel de gestão acumulada.
- Acompanhamento do fluxo por setores e operações do roteiro.
- Registro, ajuste e consulta de erros/divergências.
- Gestão de registros e auditoria de operações.
- Importação de planilhas XLSX e exportação de relatórios/históricos.
- Indicadores, gráficos, filtros e visualizações de fluxo.

## Tecnologias e arquitetura

HTML5, CSS3 e JavaScript. Chart.js e Highcharts são carregados por CDN. A persistência identificada é local ao navegador por localStorage; não foi identificado backend ou banco centralizado nos arquivos recebidos.

## Requisitos e execução

Requer navegador moderno e conexão com internet para bibliotecas e fontes externas carregadas por CDN. Para servir os arquivos localmente com o comando abaixo, utilize Python 3 instalado e execute na raiz do projeto:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Dados, segurança e limitações

A persistência é local à origem/perfil do navegador e não sincroniza entre usuários ou dispositivos. Trate como aplicação local. Antes de disponibilizar em rede, implementar autenticação/autorização no servidor, persistência compartilhada, backup e auditoria centralizada.

## Estrutura principal

- `index.html`: navegação, painéis, formulários e modais.
- `style.css`: apresentação e responsividade.
- `script.js`: estado, cache, registros, indicadores, gráficos e operações de planilha.

Consulte `PROJECT_CONTEXT.md` e `CHANGELOG.md`.
