# AlertaVida

[![tests](https://github.com/CaioOlivieri/AlertaVida/actions/workflows/test.yml/badge.svg)](https://github.com/CaioOlivieri/AlertaVida/actions/workflows/test.yml)
[![Coverage badge](https://raw.githubusercontent.com/CaioOlivieri/AlertaVida/python-coverage-comment-action-data/badge.svg)](https://github.com/CaioOlivieri/AlertaVida/tree/python-coverage-comment-action-data)

🇺🇸 **[Read in English](README.md)**

Coletor contínuo dos alertas oficiais de desastre do Brasil (CEMADEN) e dos
avisos de tempo severo (INMET), construído para medir **quão bem a cadeia de
aviso antecipa um desastre**.

> **Este não é um canal de alerta.** Em emergência, siga a Defesa Civil:
> ligue **199** (Defesa Civil) ou **193** (Bombeiros) e receba os alertas
> oficiais por SMS: mande o seu CEP para **40199**.

## Situação (em 2026-11-24)

- Rodando 24 horas por dia numa VM pequena na nuvem desde 2026-11-22.
  **99,2 %** das janelas de coleta de 5 minutos cobertas, medidas como dado,
  não estimadas.
- **931** alertas do CEMADEN no acervo, com cobertura registrada desde
  2026-09-28. Avisos do INMET coletados desde 2026-11-23.
- Um acervo aberto diário (CSV + site estático) é gerado a partir do backup.
  Ainda não foi publicado: espera as licenças dos dados (veja
  [Dados e licenças](#dados-e-licenças)).
- Próximo passo: o [observatório da cadeia de aviso](wiki/projects/warning-chain-observatory.md),
  uma análise da temporada de chuvas 2026–2027.

## O que ele faz

```mermaid
flowchart LR
    C[CEMADEN<br/>alertas, a cada 5 min] --> D[Detecção de mudanças]
    E[NASA EONET<br/>eventos globais] --> D
    D --> DB[(SQLite<br/>+ outbox transacional)]
    I[INMET<br/>avisos, a cada 30 min] --> DB
    DB --> B[Backup diário<br/>cópia fora da máquina]
    B --> A[Acervo aberto<br/>CSV + site estático]
```

- **Alertas** (CEMADEN, NASA EONET) passam pela detecção de mudanças:
  criado, atualizado, resolvido, reativado. Cada mudança é gravada na mesma
  transação que um evento na outbox.
- **Avisos do INMET** são guardados como **contexto**, nunca como alertas.
  Um aviso cobre até ~3.200 municípios; por isso, cada alerta do CEMADEN é
  anotado com os avisos vigentes no seu município no momento em que começou.
- **O acervo** é gerado a partir do backup diário, nunca do banco em uso:
  cinco CSVs com dicionário de dados gerado e um site estático pensado
  primeiro para celular.

## Destaques de engenharia

Cada decisão abaixo tem uma página na [wiki](wiki/_index.md) com as
evidências (em inglês).

- **Armadilhas de fuso horário pegas conferindo a fonte oficial.** O CEMADEN
  publica horário de Brasília sem fuso, e 756 linhas gravadas foram migradas
  uma vez ([#127](wiki/decisions/cemaden-timestamps-brasilia-time.md)). O
  JSON do INMET rotula horário de Brasília com `Z`; a mensagem CAP oficial
  provou isso ([#153](wiki/decisions/inmet-warnings-as-context.md)).
- **Medir antes de confiar na API.** O `limit=500` do EONET resolvia por
  ausência eventos ainda abertos: 184 de 229 resoluções estavam erradas. A
  consulta passou a usar uma janela de recência
  ([#124](wiki/decisions/eonet-recency-window.md)).
- **Nenhuma perda silenciosa.** Outbox transacional
  ([outbox](wiki/decisions/outbox-pattern-eventbus.md)), resolução por
  inferência só depois de ausências seguidas
  ([resolução](wiki/decisions/alert-resolution-by-inference.md)) e um
  desligamento que termina a rodada em andamento em vez de deixar um alerta
  órfão.
- **Cobertura como dado.** A tabela `rodadas` registra cada rodada de coleta
  concluída, para separar "não teve alerta" de "o coletor estava desligado"
  ([#158](wiki/decisions/open-archive-from-backup.md)).
- **Deploy endurecido.** O sandboxing do systemd levou a nota de exposição de
  8,5 para 0,5–1,2 ([#133](wiki/decisions/systemd-sandboxing.md)). Backups
  diários fora da máquina, teste de restauração
  ([#120](wiki/decisions/off-host-backup-upload.md)) e um alarme que avisa
  quando o coletor fica em silêncio
  ([#141](wiki/decisions/phase2-azure-for-students.md)).

## O que foi testado e descartado

As ideias medidas e rejeitadas ficam registradas. Elas fazem parte do
resultado.

| Ideia | Por que foi descartada |
|---|---|
| Alertas para o público | O canal oficial já existe (Defesa Civil, SMS 40199). Um terceiro emitindo alertas traz risco de confiança e jurídico. |
| Correlação entre fontes (Camada 5) | Construída e rodada em produção: 0 de 4.251 observações ligaram duas fontes. Congelada. |
| Previsão do WeatherNext como fonte | Uma grade de previsão não tem identidade de evento, e usá-la faria o projeto emitir alertas próprios. Mantida como insumo de análise offline ([#68](wiki/decisions/weathernext-anticipation-not-datasource.md)). |
| API pública na VM | Abre uma porta numa máquina de 1 GiB para leitores que ainda não existem. Um acervo estático atende a mesma necessidade. |

## Como rodar

Python 3.13 e [uv](https://docs.astral.sh/uv/).

```bash
uv sync                          # instala, com as dependências de desenvolvimento
python -m alertavida.monitor     # uma rodada de coleta, com relatório
python -m alertavida.scheduler   # serviço contínuo (Ctrl+C para parar)
```

```bash
uv run pytest                     # suíte completa, rede e sleep simulados
uv run pytest -m integration      # testes de contrato contra as APIs reais
```

Instalação em produção (VM, units do systemd, backups):
[deploy/README.md](deploy/README.md).

## Dados e licenças

- **CEMADEN**: o conteúdo do site é CC BY-ND 3.0 ("sem derivações"). Não
  está claro se isso vale para os dados dos alertas.
- **INMET**: o endpoint de avisos não tem licença publicada. Há um pedido
  pela Lei de Acesso à Informação em andamento.
- **NASA EONET**: API pública.

Enquanto as licenças não estiverem claras, o acervo é gerado, mas não
publicado.

## Licença

Código: Apache 2.0. Copyright 2026 Caio Olivieri. Veja [LICENSE](LICENSE).
