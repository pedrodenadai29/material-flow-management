# Gestão de HUB

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Chart.js](https://img.shields.io/badge/Chart.js-096B66?style=flat-square) ![XLSX](https://img.shields.io/badge/XLSX-365B89?style=flat-square)

**Demonstração:** Aplicação web local, com persistência no navegador.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/material-flow-management/actions)

## Visão geral

Aplicação web para acompanhar o fluxo interno de materiais, registrar divergências e monitorar indicadores operacionais do HUB.

## Exemplo ilustrativo

Uma diferença que desaparece no acumulado ainda pode explicar uma interrupção no turno. Confira o mesmo material e a mesma operação nas duas visões.

| Situação | Como interpretar |
| --- | --- |
| Turno com 100 unidades previstas e 96 observadas | Investigue a diferença de quatro unidades no setor de origem. |
| Ajuste posterior de quatro unidades | Confira a data e o motivo do ajuste na auditoria antes de encerrar a análise. |

## Como localizar uma divergência de fluxo?

1. Carregue a planilha XLSX e selecione o setor na visão diária. Localize o material e a operação do roteiro em que a diferença foi observada.
2. Registre a divergência e consulte os ajustes no histórico. Confira o mesmo recorte na visão acumulada para investigar recorrências.
3. O painel diário orienta a conferência do turno. O acumulado e a trilha de auditoria ajudam a explicar quando o saldo mudou.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Planilha"] --> B["Fluxo por setor"]
    B --> C["Visão diária"]
    B --> D["Acumulado"]
    C --> E["Divergências"]
    E --> F["Auditoria"]
```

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
