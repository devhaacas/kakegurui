# Kakegurui | CSHARKS

Aplicação estática para o croupier. Publique todos os arquivos na raiz do GitHub Pages. Para testar localmente, execute `python -m http.server 8000` nesta pasta e abra localhost:8000. Módulos ES precisam de HTTP.

## Arquitetura
- champions.js: pool inicial editável, não verificada contra o patch atual.
- rules.js: normalização, disponibilidade global, compatibilidade e aleatoriedade.
- storage.js: modelo e persistência local.
- roulette.js: desenho Canvas.
- audio.js: síntese sonora.
- app.js: eventos, fluxo de mesa, animação, negociações e interface.
- css/theme.css: identidade visual.

Modelo: `{players, pool, phase, log}`. Cada jogador contém `id,name,lane,team,initial,current,choice`. Para portar para Kotlin, migre primeiro rules.js e o modelo; alternativamente use WebView com servidor/origem apropriada. Não há backend nem sincronização entre aparelhos. Use uma única aba.

Modo apresentação: espaço para giro inicial, D para Dobro ou Nada, Escape ou botão para sair. No celular, use os botões da apresentação; eles desaparecem durante a animação. Horários controlados manualmente. Exporte backups. Não há arte oficial do anime; identidade inspirada na academia e logo original fornecida, com fundo branco removido e transparência PNG.
