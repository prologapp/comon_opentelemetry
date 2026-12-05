# comon_opentelemetry: visão

`comon_opentelemetry` existe para dar ao app Flutter da Prolog (`PrologFlutter`) um SDK de OpenTelemetry em Dart que funcione em celular e mande traces, métricas e logs ao collector da empresa.
É um fork de `serezhia/comon_opentelemetry`, consumido pelo app como dependência git pinada por SHA de tag (`CLAUDE.md`, `docs/RELEASING.md`).
Serve ao time do app mobile, que só vê o pin no `pubspec.yaml`, e a quem opera o collector, Mimir e Tempo.
É dono de uma coisa só: os três pacotes (`comon_otel`, `comon_otel_dio`, `comon_otel_flutter`) com as correções de prontidão mobile e o fluxo de release que gera o pin.

## O que entra

- Correção de defeito que afeta o app em produção, por TDD (teste vermelho primeiro), com ticket `PL-*` (ex.: PL-17988 scrub de URL, PL-13076 isolamento de processors, erro previsto como log).
- Garantia de "telemetria nunca quebra o host": processor, exporter ou interceptor que lança não interrompe o app nem os demais processors.
- Controle de cardinalidade e PII: sanitizar rota dinâmica, não emitir `http.route` no client, não ler `host.name` nem o `name` do iOS.
- Instrumentação Flutter e Dio que o app usa (navegação, ciclo de vida, startup, frames, erros, spans de client).
- Fluxo de release: `tool/release.sh` (`prepare`, `tag`, `back-merge`, `pin-snippet`), CHANGELOG gerado por commit convencional, CI no runner self-hosted da org.
- Specs, planos e auditoria em `docs/superpowers/`.

## O que é recusado

- Publicação no pub.dev ou suporte a consumidores fora da Prolog (`publish_to: none`; inferido: o fork não persegue paridade de API com o upstream).
- Instrumentação de biblioteca que o app não usa (outro cliente HTTP, outro framework de navegação) (inferido).
- Dependência de runtime nova em `comon_otel_flutter` sem casar o major com o do app; é o único impacto de runtime no consumidor.
- Atributo de alta cardinalidade ou fora da allow-list do spanmetrics do collector.
- Reporte de erro interno do SDK (F2.2): deferido, só com decisão nova.
- Squash, rebase, tag manual, mover ou apagar `v*`, editar `CHANGELOG.md` ou versão à mão em PR de feature.
- PR de feature direto na `main`: a base é `dev`; a `main` só recebe release e hotfix.
- Configuração do collector, Grafana ou Mimir: mora em `infraestrutura-prolog/docker/monitoring` (inferido).

## Sinais para o revisor

Alinha quando:
- o PR aponta para `dev`, tem `PL-*` e um teste que falha sem a correção;
- o diff mantém o caminho normal do host vivo quando a instrumentação lança (`try`/`catch` com o fluxo seguindo, `handler.next` no Dio);
- reduz atributos ou PII, ou documenta o novo atributo contra a allow-list;
- `melos run analyze` e `melos run test` verdes no CI, rodados com a toolchain 3.38.9 do `.fvmrc`.

Resistir quando:
- adiciona sinal, atributo ou detector "porque o spec OTel tem";
- sobe a SDK constraint além do que a 3.35.7 do app resolve;
- toca a lógica de release sem teste em `tool/test_release.sh`;
- mistura sync com o upstream e correção própria no mesmo PR.

## Perguntas em aberto para o Gabriel

1. O `origin` local é `gbtb16/comon_opentelemetry`, mas os PRs e releases (até v0.1.3, PR #27) estão em `prologapp/comon_opentelemetry`, e o checkout local parou em v0.1.2. Qual é o remoto canônico? (inferido: `prologapp`).
2. Correções genéricas (scrub de URL, isolamento de processors) devem ir também ao upstream `serezhia`, ou o fork diverge de vez?
3. Instrumentação de backend Dart (o `demo/otel_end_to_end/backend`) é escopo, ou o fork serve só ao app mobile? (inferido: só mobile).

Evidência: `README.md`, `CLAUDE.md`, `docs/RELEASING.md`, `pubspec.yaml`, `ls docs/superpowers/`, `git log --oneline -40` (até 3a7ad2d, v0.1.2), `gh pr list -R prologapp/comon_opentelemetry --state merged` (até #27).
