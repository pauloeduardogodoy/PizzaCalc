# 📝 CHANGELOG — PizzaCalc

> **PT** · Histórico de mudanças do app. Segue versionamento semântico
> (**MAJOR.MINOR.PATCH**): MINOR = nova funcionalidade, PATCH = correção/ajuste.
> Datas no formato AAAA-MM-DD.
>
> **EN** · App change history. Uses semantic versioning (**MAJOR.MINOR.PATCH**):
> MINOR = new feature, PATCH = fix/tweak. Dates as YYYY-MM-DD.

> ℹ️ **Nota · Note** — O versionamento no app começou em **v1.2.0** (2026-09-25); as entregas
> anteriores foram commits de construção da base (calculadora, cronograma, PWA, diário, abas,
> rebranding "PizzaCalc") sem número de versão, resumidas na seção final. · *App versioning started
> at **v1.2.0** (2026-09-25); earlier work were foundational commits with no version number,
> summarized in the last section.*

---

## 🇧🇷 Português

### v1.33.14 — Textos por modo: maturação e appretto · 2026-11-27

- **v1.33.14** — Revisão dos textos do "mão na massa" e do cronograma para os modos de fermentação. <b>Maturação (geladeira):</b> o item "entre 12h e 48h" (errado para o modo 24h, que matura ~9,5h) agora mostra o <b>tempo calculado para o modo</b>. <b>Appretto no modo 8h:</b> as faixas de temperatura (~4h / 2,5–3h), calibradas para o ciclo longo, foram trocadas por <b>"o appretto previsto neste modo é de Xh; ambiente quente encurta e frio alonga"</b>, no cronograma e no "mão na massa". Os demais modos não mudam.

### v1.33.13 — Poolish no "mão na massa" por modo · 2026-11-27

- **v1.33.13** — No passo <b>Poolish</b> do modo <b>"mão na massa"</b>, o texto deixou de fixar <b>~20h</b> e <b>"2h fora da geladeira + o restante na geladeira"</b>. Agora a antecedência mostra o tempo <b>do modo escolhido</b> (8h, 24h, 48h ou 53h) e, no modo 8h, diz que o poolish fica <b>todo em temperatura ambiente</b>, sem geladeira.

### v1.33.12 — Maturação ambiente no "mão na massa" · 2026-11-27

- **v1.33.12** — No passo de maturação do modo <b>"mão na massa"</b> com a maturação em <b>temperatura
  ambiente</b> (modo 8h): a caixa de horários deixou de dizer <b>"À geladeira"</b> e passou a dizer
  <b>"Início da maturação"</b>; o item de tempo trocou o texto genérico por <b>"siga o cronograma, mas
  confira a massa: o ponto vale mais que o relógio"</b>; e foi adicionado um <b>aviso</b> de que ambiente
  quente acelera a fermentação (este modo usa mais fermento). Os textos são genéricos até os números
  do modo 8h serem validados em fornada real. Os demais modos não mudam.

### v1.33.11 — Captura processa quando o app volta estável · 2026-11-05

- **v1.33.11** — Causa raiz do erro ao tocar <b>OK</b> rápido na câmera: o app processava a foto
  <b>no exato momento</b> em que o Android ainda restaurava o WebView (que fora descarregado
  enquanto a câmera estava na frente) e liberava a memória da câmera — somando picos e estourando.
  Era por isso que <b>esperar ~5 s</b> antes do OK funcionava. Agora o app <b>não processa na hora</b>:
  guarda a foto, mostra <b>"Processando foto…"</b> e só decodifica/salva quando a janela volta a
  ficar <b>visível/em foco</b> (eventos <code>visibilitychange</code>/<code>pageshow</code>/<code>focus</code>)
  mais uma pequena folga — automatizando a espera que antes era manual.

### v1.33.10 — Fim da decodificação dupla da foto · 2026-11-05

- **v1.33.10** — Ataca a causa real do pico de memória na captura (Fase 1). A versão anterior ainda
  <b>decodificava a imagem inteira duas vezes</b> (uma só para ler as dimensões). Agora as dimensões
  são lidas de forma <b>barata</b> (sem pintar a imagem gigante num canvas) e a foto é decodificada
  <b>uma única vez, já no tamanho reduzido</b>. A conversão final usa <code>toBlob</code> (menor pico
  que <code>toDataURL</code>). Deve reduzir bastante o aviso "memória insuficiente". <i>(A solução
  estrutural — guardar as fotos em IndexedDB em vez de base64 no localStorage — fica para uma Fase 2
  futura, registrada no backlog.)</i>

### v1.33.9 — Menos memória ao processar a foto · 2026-11-05

- **v1.33.9** — Reduz o <b>pico de memória</b> ao processar a foto da câmera (causava no Android o
  aviso "memória insuficiente"). Agora, quando o aparelho suporta, a imagem é <b>decodificada já no
  tamanho reduzido</b> (via <code>createImageBitmap</code> com redimensionamento), em vez de
  expandir a foto inteira na memória; se não houver suporte, usa o método anterior (com segurança).
  As fotos de preço também ficaram um pouco <b>menores</b> (lado máx. 600 px). Vale para o diário
  também. Não elimina 100% o limite do aparelho, mas reduz bastante a ocorrência.

### v1.33.8 — Captura de preço: diagnóstico e tolerância · 2026-11-05

- **v1.33.8** — A tentativa anterior não resolveu a captura que "não salva nada". Agora o fluxo
  **deixou de abortar em silêncio** quando a câmera entrega o arquivo **sem tipo** (`image/*`
  vazio, comum em alguns Android) — essa era a causa provável. Além disso, se ainda falhar, o aviso
  diz **em qual etapa** (ler/decodificar/canvas/salvar/confirmar) e o **erro real**, e há uma
  **conferência** de que a foto realmente persistiu. Objetivo: capturar a causa no aparelho.

### v1.33.7 — Correção: captura de preço não salvava · 2026-11-05

- **v1.33.7** — Corrige a **captura rápida de preço**, que tirava a foto mas **não salvava nada**.
  A causa era o input de câmera ter o `value` zerado **antes** de o arquivo ser lido — em alguns
  WebView do Android isso invalidava a imagem antes da compressão. Agora o input só é liberado
  **depois** que o processamento termina de ler a foto.

### v1.33.6 — Ajuda em dia (fluxo, Preços, cor) · 2026-11-05

- **v1.33.6** — Ajuda sincronizada: o card <b>"Começando"</b> agora lista as abas na <b>ordem real
  do fluxo</b> (Cronograma → Receita → Preparo → Diário) e cita as abas de apoio, incluindo a nova
  aba <b>Preços</b>. O card <b>"Dicas de uso"</b> passou a mencionar <b>Cor</b> junto de
  tema/estilo/idioma/unidades.

### v1.33.5 — Apagar fotos da tabela de preços (liberar espaço) · 2026-11-05

- **v1.33.5** — Na **tabela de preços**, agora dá para **apagar a foto** mantendo os dados: um **×**
  na miniatura remove a foto daquela linha, e o botão **"Limpar todas as fotos"** (no rodapé da
  tabela) remove as fotos de **todos os registros revisados** de uma vez. O rodapé também mostra
  **quantas fotos** há e o **espaço aproximado** que ocupam, para ajudar a decidir. Em todos os
  casos, os dados digitados (data, mercado, produto, marca, preços) são preservados — some só a
  imagem (comprovante). Linhas sem foto mostram "—".

### v1.33.4 — Captura de preço: contador fiel e menos memória · 2026-11-05

- **v1.33.4** — Correção na **captura de preço**: quando o armazenamento enchia, a foto não era
  salva mas o **contador da visita somava mesmo assim** (o erro de cota era engolido). Agora a
  gravação é **verificada de verdade** — o contador só sobe quando a foto é realmente gravada; se
  falhar, avisa e **não conta**. Capturas rápidas em sequência foram **serializadas** (evita perder
  uma foto por sobrescrita). Para reduzir o erro de memória do Android ao processar a foto da
  câmera, as fotos de preço agora são **menores** (comprovante: lado máx. 720 px, qualidade 0,6) e
  o canvas/imagem são liberados logo após comprimir.

### v1.33.3 — Editar/excluir linhas da tabela de preços · 2026-11-05

- **v1.33.3** — A **tabela de preços** ganhou, em cada linha, botões de **editar** e **excluir**.
  Editar devolve o registro para o card **"A revisar"** (com o formulário completo) e rola até ele;
  excluir remove o registro (com confirmação). Os botões não saem na impressão.

### v1.33.2 — Card "Ajuste a produção" colapsável · 2026-11-05

- **v1.33.2** — O card **"Ajuste a produção"** (fixo acima das abas) agora é **colapsável**: toque no
  título para recolher/expandir. É **independente** dos cards das abas — os botões "expandir/recolher
  cards" (da aba e global) não o afetam. O estado fica salvo neste aparelho.

### v1.33.1 — Tabela de preços não estoura no celular · 2026-11-05

- **v1.33.1** — Correção: a **tabela de preços** (7 colunas) estourava a largura da tela no celular.
  Agora ela fica num container com **rolagem horizontal** (rola dentro da caixa, sem empurrar a
  página); produto/marca podem quebrar em duas linhas e os filtros encolhem sem transbordar.

### v1.33.0 — Aba Preços (preços de mercado) · 2026-11-05

- **v1.33.0** — Nova aba **Preços** (entre Diário e Referência) para anotar o preço de insumos nas
  compras, em dois momentos:
  - **Captura rápida** (no mercado): o botão **Capturar preço** tira só a foto da etiqueta e cria um
    registro **pendente** com a **data automática** — sem digitar nada. Um **contador** mostra
    quantas fotos foram batidas **nesta visita** (com botão "Encerrar visita" para zerar).
  - **A revisar** (em casa): cada foto pendente vira um formulário — **mercado**, **produto**,
    **marca** e **preço por unidade e/ou por kg**. Os campos **autocompletam** com os valores já
    usados. Toque na foto para ampliar.
  - **Tabela de preços**: os registros revisados, com **filtro** por produto/mercado, **destaque do
    menor preço** por produto, **exportar CSV** e **imprimir** (modo só-tabela).
  - As fotos são comprimidas e guardadas no aparelho (comprovante) e **entram no backup completo**.
  Ajuda e README atualizados; chave nova `pizzaPrecosMercado`.

### v1.32.3 — Barra do sistema preta · 2026-11-05

- **v1.32.3** — Cor da barra do sistema alterada para **preto** (`#000000`) nos dois temas, no
  `theme_color` do manifest e no `<meta theme-color>` dinâmico. **Reinstale o app** no Android para
  o sistema reler o manifest.

### v1.32.2 — Cor da barra do sistema (correção) · 2026-11-05

- **v1.32.2** — Correção da tentativa anterior: `theme_color: "transparent"` é **inválido** num
  manifest de PWA e era **ignorado** pelo Android, que caía num fallback **laranja** (cor dominante
  do app). Trocado por uma cor **sólida e válida**: a barra do sistema agora usa **quase preto**
  (`#17140f`) via `theme_color` do manifest, e o `<meta theme-color>` dinâmico acompanha o fundo do
  tema (claro → bege; escuro → quase preto) onde o Android respeitar. A barra deixa de ser laranja.
  **Observação honesta:** num PWA instalado pelo Chrome não há como forçar a barra de navegação
  *translúcida de verdade* (edge-to-edge real) — isso depende de empacotar como app nativo/TWA
  (plano futuro de Android). **Reinstale o app** no Android para o sistema reler o manifest.

### v1.32.1 — Barra do sistema edge-to-edge (transparente) · 2026-11-05

- **v1.32.1** — No Android instalado, a **barra de navegação do sistema** (voltar/home/recentes)
  deixava de acompanhar o app e ficava **laranja** nos dois temas — herança do `theme_color` fixo
  do manifest. Agora o app usa **edge-to-edge**: a barra fica **transparente/translúcida** e o app
  desenha atrás dela, deixando o Android aplicar sua translucidez padrão (combina com claro e
  escuro automaticamente, sem cor própria). O `theme_color` do manifest e o `<meta theme-color>`
  passaram a **transparente**, e o conteúdo ganhou respiro de **área segura**
  (`env(safe-area-inset-*)`) no corpo e na barra de abas para nada ficar escondido atrás das barras
  do sistema. **No Android instalado, reinstale o app** (Configurações do site → Limpar e redefinir
  + reinstalar) para o sistema reler o manifest.

### v1.32.0 — Mais cores + seletor por amostras · 2026-11-05

- **v1.32.0** — Três **cores de destaque** novas: **Roxo**, **Teal** e **Terracota** (somam-se a
  Laranja/Azul/Cinza/Verde — agora **7 no total**). E o seletor de **Cor** (Config → Aparência)
  deixou de usar botões de texto: agora são **amostras de cor (swatches)**, mais compactas e
  intuitivas. A amostra selecionada ganha um **anel**, e a **forma acompanha o estilo** (redonda no
  Clássico, quadrada no Flat). Cada amostra tem tooltip e rótulo acessível com o nome da cor
  (traduzidos PT/EN). Como a cor **Teal** puxa para o verde, nela o indicador de **sucesso/pronto**
  também vira **âmbar** (como já acontece no Verde).

### v1.31.0 — Cor de destaque (Laranja/Azul/Cinza/Verde) · 2026-11-05

- **v1.31.0** — Novo controle **Cor** na aba **Config → Aparência** (logo abaixo de *Tema*):
  troca a cor de marca/ação do app (botões, abas, realces, slider) entre **Laranja** (padrão),
  **Azul**, **Cinza** e **Verde**. Funciona junto com qualquer **tema** (claro/escuro/auto) e
  **estilo** (Clássico/Flat) — muda só a cor de destaque, não a forma. Na cor **Verde**, o
  indicador de **sucesso/pronto** passa a **âmbar** para não se confundir com a marca. A cor da
  barra do navegador (theme-color) acompanha a cor escolhida no tema claro. Preferência salva no
  aparelho (`pizzaCor`); padrão **Laranja**.

### v1.30.0 — Fases próprias por modo de fermentação · 2026-10-27

- **v1.30.0** — **Fluxo do cronograma em 3 passos:** (1) escolher o **modo de fermentação**
  (8h/24h/48h/53h) — só marca o modo e ajusta o fermento; (2) definir a **hora de assar**; (3) o
  app **calcula o início do poolish**. Os botões de modo não definem mais a data sozinhos (o campo
  de hora ao lado deles foi removido), e "Início do poolish" virou um campo **calculado** (abaixo
  da hora de assar). Cada **modo** tem **fases próprias** (antes todos usavam as do ciclo longo):
  poolish e appretto fixos por modo; a maturação em bloco é o "resto" (quanto mais tempo, mais
  maturação a frio):
  - **8h:** poolish 2h · maturação ~3,5h **em temperatura ambiente** · appretto 2h.
  - **24h:** poolish 10h · maturação ~9,5h (geladeira) · appretto 4h.
  - **48h:** poolish 15h · maturação ~28,5h (geladeira) · appretto 4h.
  - **53h:** poolish 20h · maturação ~28,5h (geladeira) · appretto 4h (ciclo validado).
  No modo **8h** os textos das etapas se adaptam: o **poolish** fica "em temperatura ambiente
  (não vai à geladeira)" e a **maturação** aparece como **"temperatura ambiente"**. (A água da
  massa final segue **gelada** em todos os modos — a Halo Core aquece a massa na sova.) Os
  **alertas** passaram a respeitar cada modo (não acusam mais maturação "curta" indevidamente nos
  modos rápidos). Ao fugir do horário incômodo, só a **maturação** estica (poolish/appretto ficam
  fixos). Valores a calibrar na prática.

### v1.29.0 — Modos de fermentação no Cronograma · 2026-10-26

- **v1.29.0** — Os atalhos do Cronograma agora são **modos de fermentação** (tempo total de
  maturação): **8h · 24h · 48h · 53h**. Ao escolher um:
  - define o dia de **assar** (hoje + o tempo, arredondado em dias, às **19:00**) e **preenche o
    início do poolish** recuando o tempo do modo;
  - **ajusta o fermento** conforme o tempo — mais curto, mais fermento (referência: 8h ≈ 0,60% ·
    24h ≈ 0,20% · 48h ≈ 0,12% · 53h ≈ 0,10% da farinha; sempre com poolish, dividido entre poolish
    e massa final como de costume);
  - se a **massa final** cair no horário incômodo (22:00–05:00), o início é **deslocado** um pouco
    para fugir da madrugada (o tempo total vira aproximado; a hora de assar fica em 19:00).
  O rótulo dos atalhos passou de "Assar" para **"Maturação"**. Uma nota na tabela de ingredientes
  mostra o modo ativo e o fermento resultante. **Valores de fermento são de referência — calibre
  pelo seu diário de fornadas.** O modo fica salvo (`pizzaFermModo`), padrão 53h.

### v1.28.1 — Tempo longo em dias e horas · 2026-10-26

- **v1.28.1** — Na faixa **"Próximo"** do cronograma (e demais durações), tempos **acima de 72h**
  passam a ser mostrados como **"N dias e XhYY"** (ex.: "3 dias e 8h30") em vez de um número
  grande de horas. Até 72h, segue no formato em horas. Bilíngue.

### v1.28.0 — Toque tátil ao concluir etapas · 2026-10-26

- **v1.28.0** — Um **toque curto de vibração** confirma quando você marca uma etapa como
  concluída — tanto no **checklist do cronograma** quanto ao avançar um passo no **modo "mão na
  massa"**. É um pulso leve e único (bem diferente da vibração forte dos alarmes de timer, que já
  existia). Só em aparelhos com suporte a vibração.

### v1.27.1 — Logo claro na impressão · 2026-10-26

- **v1.27.1** — Na **impressão**, o logo passa a ser sempre a versão de **fundo claro** — no tema
  escuro o logo preto ficava estranho sobre o papel branco. A troca ocorre no `beforeprint` e é
  revertida no `afterprint` (vale para Ctrl+P e para os botões de imprimir).

### v1.27.0 — Abas na ordem do fluxo · 2026-10-26

- **v1.27.0** — As abas foram **reordenadas para seguir o fluxo real de uma fornada**:
  **Cronograma → Receita → Preparo → Diário** (· Referência · Ajuda · Config). O planejamento da
  data (Cronograma) é o início de tudo, então agora é a **primeira aba** e o app **abre nela por
  padrão**. O interruptor da Config virou **"Sempre iniciar no Cronograma"**. O "Imprimir tudo"
  continua com a ficha na página 1 e o cronograma na 2.

### v1.26.0 — Índice na aba Referência · 2026-10-26

- **v1.26.0** — A aba **Referência** ganhou um **índice de atalhos** (chips) no topo: Farinhas ·
  Farinha e hidratação · Recheios · Velocidades · Glossário · Problemas. Tocar num chip **abre o
  card correspondente e rola até ele**, sem precisar procurar rolando. Não aparece na impressão.

### v1.25.0 — Boas-vindas + ajuste do cronograma · 2026-10-26

- **v1.25.0** — Novo **card de boas-vindas** na primeira abertura: explica o fluxo das abas
  (Cronograma → Receita → Preparo → Diário) e o botão "Mão na massa". Traz um **seletor de idioma
  com bandeiras (PT/EN)** logo no topo, para trocar o idioma já no primeiro acesso sem precisar ir
  às Configurações. É dispensável ("Entendi" some e não volta) e pode ser **revisto** pelo link
  "↻ Rever boas-vindas" em *Ajuda → Sobre*. Preferência em `pizzaOnboardingVisto`.
- No **Cronograma**, mudar manualmente a **hora de assar** agora **reposiciona o início do
  poolish automaticamente** (mesma regra dos atalhos Hoje/Amanhã/Depois); editar o início segue
  como ajuste fino manual.

### v1.24.0 — "Mão na massa" retoma de onde parou · 2026-10-26

- **v1.24.0** — O modo **"mão na massa"** agora **lembra o progresso** da fornada: ao reabrir,
  volta no passo em que você estava (em vez de começar sempre do poolish) e **marca os passos
  concluídos** (selo "✓ Concluído" + contador no rodapé). Um botão **"↺ Recomeçar"** no topo zera
  o progresso para uma nova fornada (o modo também recomeça sozinho se a última já estava toda
  concluída). O progresso é salvo neste aparelho (`pizzaMnm`). Bilíngue.

### v1.23.0 — Atalhos de data no cronograma · 2026-10-26

- **v1.23.0** — Novos **atalhos** no topo do cronograma: **Assar Hoje · Amanhã · Depois** + uma
  **hora** (padrão 19:00). Um toque define a data de assar e **preenche o início do poolish
  automaticamente** (recuando a duração padrão de ~53h), poupando os 8 selects no caso comum. Os
  campos detalhados (início/assar) continuam disponíveis para ajuste fino, e mexer neles desmarca
  o atalho. Bilíngue.

### v1.22.0 — Botão "próximo passo" · 2026-10-26

- **v1.22.0** — Um botão discreto no rodapé de cada aba do fluxo dá o **fio condutor** de uma
  fornada, na ordem real: **Cronograma → Receita → Preparo → Diário**. No Diário, o botão vira
  **"Nova fornada: Cronograma"**, fechando o ciclo para a próxima. As abas de consulta
  (Referência, Ajuda, Config) não têm o botão. Não aparece na impressão.

### v1.21.1 — Layout do estimador de pessoas · 2026-10-26

- **v1.21.1** — No estimador por nº de pessoas, os botões de apetite foram para uma **linha
  própria** abaixo do campo "Pessoas", com o rótulo **"Apetite"** na frente — fica mais claro e
  respira melhor no celular.

### v1.21.0 — Discos por nº de pessoas · 2026-10-26

- **v1.21.0** — Novo **estimador por nº de pessoas** no topo do card de produção (aba Receita):
  informe quantas **pessoas** e o **apetite** (Leve · Normal · Faminto) e o app sugere o nº de
  **discos**, preenchendo o controle existente (ingredientes, molho, compras e custo recalculam
  a partir dele). O fator por pessoa é **Leve = 0,5 · Normal = 0,7 · Faminto = 1,0** pizza. O
  slider de discos continua editável na mão. Pessoas + apetite ficam salvos no aparelho
  (`pizzaPessoas`). Bilíngue.

### v1.20.0 — Retomar a última aba · 2026-10-26

- **v1.20.0** — O app agora **reabre na última aba** que você estava usando, em vez de voltar
  sempre para a Receita — ótimo para continuar de onde parou no meio de uma fornada (ainda mais
  com os timers que já persistem). A aba é lembrada neste aparelho (`pizzaAbaAtiva`). Para quem
  prefere o comportamento antigo, há um novo interruptor **"Sempre iniciar na aba Receita"** no
  card *Dados e layout* da aba Config (desligado por padrão).

### v1.19.1 — Ajuste do status da cocção · 2026-10-26

- **v1.19.1** — No status da cocção, removido o contador de segundos do texto "Assando…" (o
  relógio grande logo acima já mostra o tempo) e arredondados os segundos para inteiro nos
  textos de "ponto ideal" e "passou de 140 s" (antes, com a contagem pelo relógio, apareciam
  casas decimais, ex.: "20.005s").

### v1.19.0 — Timers que não se perdem · 2026-10-26

- **v1.19.0** — Os três timers (mistura, pré-aquecimento e cocção) agora **sobrevivem a
  bloquear a tela, trocar de app ou recarregar a página**. O tempo passou a ser contado pelo
  **relógio real** (não por um contador em memória): ao voltar ao app, o tempo restante está
  correto, e o **alarme dispara mesmo que a etapa tenha terminado com o app em segundo plano**.
  O estado dos timers é salvo neste aparelho (chave `pizzaTimers`) e reavaliado ao reabrir e
  ao voltar o app ao primeiro plano. Observação: por regra dos navegadores, o **som** do alarme
  só retoma após o primeiro toque na tela; a vibração, a notificação e o destaque visual
  aparecem na hora.

### v1.18.0 — Estilo visual Flat · 2026-10-26

- **v1.18.0** — Novo seletor de **estilo visual** na aba Config (card Aparência, abaixo do
  tema): **Clássico** (o visual original, arredondado — padrão) ou **Flat** (mais clean e
  sóbrio: linhas retas, botões e cards planos, sem sombras, abas com indicador em barra). É só a
  "forma" — a paleta de cores dos temas claro e escuro é a mesma nos dois estilos. A preferência
  fica salva neste aparelho e entra no backup completo.

### v1.17.1 — Correção do modo avançado no import · 2026-09-29

- **v1.17.1** — Correção: restaurar um backup não desliga mais o modo avançado (a preferência é do
  aparelho e agora é preservada através da importação). Antes, importar um backup feito sem o modo
  avançado fazia a opção "Buscar backups online" sumir.

### v1.17.0 — Backup online + nome com hora · 2026-09-29

- **v1.17.0** — O nome do arquivo de backup passou a incluir **data e hora**
  (`pizzacalc-backup-AAAA-MM-DD_HH-MM-SS.json`), para não sobrescrever backups do mesmo dia.
  Adicionado um **recurso avançado** (opt-in) de **importar backup de um repositório online**:
  lista os backups disponíveis e permite escolher um para restaurar. Importar sobrescreve os dados
  do aparelho (com confirmação).

### v1.16.1 — Botões com texto no celular · 2026-09-29

- **v1.16.1** — No celular, os botões de dados passam a mostrar ícone **+ texto** (antes só o
  ícone): Registrar fornada, Exportar, Importar (Diário), Exportar/Importar tudo (Backup e Dados),
  Adicionar ao calendário, Resetar layout dos cards e Baixar APK. O botão "Exportar / compartilhar"
  do diário virou só **"Exportar"**.

### v1.16.0 — Download do APK · 2026-09-29

- **v1.16.0** — Novo card **"Android APP"** na aba Config (abaixo de "Dados e layout") com um
  botão para **baixar o APK** e instalar o app no Android. O service worker não cacheia o `.apk`
  (evita guardar o binário grande no aparelho).

### v1.15.2 — Logo por tema · 2026-09-29

- **v1.15.2** — O logo do cabeçalho agora acompanha o tema: versão preta (`icon-512_black.png`)
  no tema escuro (manual ou automático) e a versão padrão no tema claro.

### v1.15.1 — Ajuda atualizada · 2026-09-29

- **v1.15.1** — Correção: a aba **Ajuda** estava desatualizada. Adicionado o card **"Aba
  Configurações"** (que faltava) e atualizados os cards de Cronograma (marcador "agora"), Diário
  (nota 1–5, ordenar/filtrar, comparar), Referência (Farinha e hidratação) e Dicas (tema/idioma/
  unidades agora ficam na aba Config).

### v1.15.0 — Unidades Internacional/Imperial · 2026-09-29

- **v1.15.0** — Novo seletor de **unidades** na aba Config (abaixo do idioma): alterna toda a
  exibição entre **Internacional** (gramas, °C) e **Imperial** (onças/libras, °F). Pesos em oz e
  o total da massa em lb; temperaturas em °F, inclusive os campos do card de água (que passam a
  aceitar entrada em °F). Os cálculos internos e os dados salvos permanecem em gramas e °C — só a
  apresentação e a entrada mudam. Preferência salva.

### v1.14.0 — Cronograma: marcador "agora" · 2026-09-29

- **v1.14.1** — Correção: um erro de inicialização (variável acessada antes da declaração)
  travava o carregamento do app após a v1.14.0, deixando botões e recursos sem responder. Boot
  restaurado.
- **v1.14.0** — O cronograma ganhou um marcador **"agora"**: uma faixa no topo mostra em qual
  etapa você está pelo relógio e qual a próxima ação (com o tempo restante), e a etapa em
  andamento fica destacada com um selo "Agora". Atualiza sozinho (a cada 30 s) enquanto o card
  está aberto; não usa notificação. Também indica "produção concluída" após o horário de assar.

### v1.13.0 — Diário: nota, filtro/ordenação e comparação · 2026-09-29

- **v1.13.0** — Diário de fornadas ganhou três recursos: **nota de 1 a 5 estrelas** por fornada;
  **ordenar** (mais recente / mais antiga / melhor nota) e **filtrar** (todas / só favoritas) a
  lista; e um modo **comparar** que mostra duas fornadas lado a lado numa tabela (produção,
  temperaturas, massa, forno, atrito e observações). A nota entra no export/import.

### v1.12.0 — Tabelas de farinha e hidratação · 2026-09-29

- **v1.12.2** — Card "Farinha e hidratação" movido para logo abaixo do card "Farinhas" (agrupa as
  referências de farinha).
- **v1.12.1** — Correção: a tabela "Farinha e massa: exemplos" (larga) passou a rolar na horizontal
  no celular, em vez de estourar a largura da tela.
- **v1.12.0** — **Card "Farinha e hidratação"** na aba Referência (abaixo da Tabela de velocidades):
  quatro tabelas de referência — proteína → hidratação, força (W) → hidratação, aumento de volume
  na puntata, e exemplos de produto (W/hidratação/repouso/estrutura). Estático, bilíngue, valores
  indicativos. (Fonte: tabelas em `support/tables/`.)

### v1.11.x — Preferências, refinamentos e refatoração · 2026-09-29

- **v1.11.25** — Card "Sobre": `© 2026`, versão, `Ooni® Halo Core™` e `Fornetto® Slim™` em negrito.
- **v1.11.24** — Card "Sobre": duas linhas finas tracejadas separando os blocos de texto.
- **v1.11.23** — Correção: parar o alarme no **guia de mistura** volta a etapa ao estado inicial.
- **v1.11.22** — Correção: botão de parar alarme dos **timers do forno** via propriedade `onclick`
  (corrige o clique que reiniciava o timer).
- **v1.11.21** — Parar o alarme dos **timers do forno** volta ao estado inicial; remove o sino
  emoji duplicado do botão (fica só o ícone SVG).
- **v1.11.20** — Refatoração: partes comuns dos dois timers do forno consolidadas em helpers.
- **v1.11.19** — Refatoração: acesso ao `localStorage` centralizado em helpers
  (`lsGet`/`lsSet`/`lsGetJSON`/`lsSetJSON`).
- **v1.11.18** — Refatoração: funções `toggle*` unificadas em `toggleCard`; remove CSS, ícones e
  i18n órfãos.
- **v1.11.1–v1.11.17** — Ajustes de layout do cabeçalho, rodapé, card "Sobre" e da aba Config
  (agrupados no mesmo lote da v1.11.0).
- **v1.11.0** — **Aba "Configurações" (7ª aba).** Reúne as preferências: **Aparência** (tema
  auto/claro/escuro + idioma PT/EN, movidos do cabeçalho), **Preparo** (ajuste de fermento pela
  temperatura), **Notificações do cronograma** e **Dados e layout** (atalho de backup + resetar
  layout dos cards). O cabeçalho ficou só com "Mão na massa" e "Manter tela ligada".

### v1.10.x — Tema claro/escuro/automático · 2026-09-28

- **v1.10.2** — Ajustes finais do rodapé e do card "Sobre"; `theme-color` dinâmico.
- **v1.10.0** — **Tema claro/escuro/automático.** Três estados via `data-tema`; automático segue o
  sistema em tempo real; preferência salva. Refatoração das cores em variáveis semânticas
  (mantendo o claro idêntico) + paleta escura (grafite quente, laranja/verde preservados).

### v1.9.x — Fração de poolish ajustável + correções · 2026-09-28

- **v1.9.12** — Notificações via service worker (`showNotification`) para funcionar no PWA
  instalado + vibração; handler `notificationclick`.
- **v1.9.11** — Aviso de farinha duplicada encurtado para "Nome repetido"; células alinhadas ao topo.
- **v1.9.10** — Corrige travamento na validação de farinha duplicada (feedback não-modal, sem loop
  de foco; limpa nome duplicado no blur; destaca duplicatas já salvas).
- **v1.9.9** — Nome de farinha duplicado devolve o foco ao campo (preserva o texto) em vez de limpar.
- **v1.9.8** — Bloqueia nome de farinha duplicado (valida no blur, avisa e limpa).
- **v1.9.7** — Mexer num controle limpa a seleção do perfil (volta a "- selecionar um perfil -").
- **v1.9.6** — Confirma antes de sobrescrever perfil de mesmo nome (evita perda acidental).
- **v1.9.5** — Inclui a fração de poolish nos perfis salvos (perfis antigos assumem 45%).
- **v1.9.4** — Move "Estilo da borda" para fora do grid de controles (largura total).
- **v1.9.3** — Desktop: controles em 2 colunas (discos/peso · hidratação/poolish); estilos da borda
  em linha única.
- **v1.9.2** — Remove "(da água)" do rótulo do slider de poolish.
- **v1.9.1** — Subtítulo 45%, slider do poolish abaixo da hidratação, receita padrão reseta
  poolish = 45%.
- **v1.9.0** — **Fração de poolish ajustável (45–100% da água).** 4º controle de produção; poolish
  1:1 com fermento proporcional. Correção de conceito: o antigo "30%" era ~45% da água.

### v1.8.x — Avisos dos timers no relógio + marcas · 2026-09-28

- **v1.8.3** — `Fornetto® Slim™` na nota de marcas (card Sobre) e no rodapé.
- **v1.8.2** — `Ooni® Halo Core™` na nota de marcas (card Sobre) e no rodapé.
- **v1.8.1** — Texto do card "Sobre" mais acolhedor (PT/EN, com emojis).
- **v1.8.0** — **Avisos dos timers** espelhados no smartwatch: ao fim dos timers (mistura, forno
  pré-aquecido, ponto ideal e limite da cocção), além do som o app vibra e notifica.

### v1.7.x — Notificações do cronograma · 2026-09-28

- **v1.7.1** — Rótulos "Ativar notificações" e "Avisar antes" na mesma linha dos botões.
- **v1.7.0** — **Notificações do cronograma.** Notificações do navegador por etapa (com lembrete
  configurável antes) + exportar `.ics` para o calendário/smartwatch (funciona com o app fechado).

### v1.6.x — Recheios: expandir/recolher · 2026-09-25

- **v1.6.1** — Alinha o botão expandir/recolher dos recheios ao padrão dos demais.
- **v1.6.0** — Botão "Expandir todas / Recolher todas" na biblioteca de recheios.

### v1.5.x — Biblioteca de recheios · 2026-09-25

- **v1.5.3** — Recheios ordenados alfabeticamente por idioma.
- **v1.5.2** — Remove rodelas de tomate da Muçarela e da Marguerita.
- **v1.5.1** — Recheios revistos: 11 combinações na ordem definida, montagem pela sequência.
- **v1.5.0** — **Biblioteca de recheios / combinações** (card estático na aba Referência).

### v1.4.x — Hidratação assistida · 2026-09-25

- **v1.4.3** — Mais espaço entre o valor da hidratação e o estilo da borda.
- **v1.4.2** — Botões de estilo de borda no feminino (Equilibrada/Macia).
- **v1.4.1** — Rótulo "Estilo da borda" e notas ajustadas (feminino no PT).
- **v1.4.0** — **Ajuste de hidratação assistido.** Estilos (crocante/equilibrado/macio/canotto)
  movem o slider para a hidratação sugerida, ajustada pela temperatura ambiente.

### v1.3.x — Molho: orégano e pimenta em gramas · 2026-09-25

- **v1.3.0** — Orégano e pimenta do molho em gramas (escalam com os discos); tabela do molho sem
  correlação de latas/colheres.

### v1.2.x — Molho quantificado (primeira versão numerada) · 2026-09-25

- **v1.2.0** — **Sal e azeite quantificados no molho** (escalam com o nº de discos).

### Base do app (antes do versionamento numérico) · 2026-08-21 a 2026-09-25

> Commits de construção, sem número de versão. Compõem o núcleo do PizzaCalc:

- **2026-08-21 a 09-11** — Protótipo: guia da pizza napolitana, cronograma (v1/v2/v3), calculadora
  de massa, cronograma interativo/planejável com modos de impressão, PWA (`index.html`, start_url,
  cache).
- **2026-09-21 a 09-24** — Núcleo do app: ferramentas (mistura na Halo Core com timers, DDT, guia
  do forno Fornetto Slim, carga da cuba, perfis, Wake Lock); diário de fornadas (atrito real,
  favoritar, "Repetir", galeria de fotos com lightbox, Insights SVG, ficha de farinhas/blend);
  custo por pizza + histórico de preços; ajuste de fermento por temperatura (Q10); dicas
  contextuais; navegação por abas + rebranding "PizzaCalc"; ícones nos botões (3 fases); glossário;
  solução de problemas; lista de compras; aba "Ajuda"; modo "mão na massa" amarrado ao cronograma;
  expandir/recolher cards; splash/ícones do Android.
- **2026-09-25** — Reorganização da pasta (`app_web` / `app_android` / `support`); descarte da
  versão standalone; setup Android (TWA/APK).

---

## 🇺🇸 English

### v1.33.14 — Per-mode texts: maturation and appretto · 2026-11-27

- **v1.33.14** — Review of the "hands-on" and schedule texts for the fermentation modes. <b>Maturation (fridge):</b> the "between 12h and 48h" item (wrong for 24h mode, which matures ~9.5h) now shows the <b>time computed for the mode</b>. <b>Appretto in 8h mode:</b> the temperature ranges (~4h / 2.5-3h), calibrated for the long cycle, were replaced by <b>"the planned appretto in this mode is Xh; a warm room shortens it and a cool one lengthens it"</b>, in the schedule and in "hands-on". Other modes are unchanged.

### v1.33.13 — Poolish in "hands-on" mode per mode · 2026-11-27

- **v1.33.13** — In the <b>Poolish</b> step of <b>"hands-on"</b> mode, the text no longer fixes <b>~20h</b> and <b>"2h at room temperature + the rest in the fridge"</b>. The lead time now shows the <b>chosen mode's</b> time (8h, 24h, 48h or 53h) and, in 8h mode, says the poolish stays <b>entirely at room temperature</b>, no fridge.

### v1.33.12 — Room-temperature maturation in "hands-on" mode · 2026-11-27

- **v1.33.12** — In the maturation step of <b>"hands-on"</b> mode with <b>room-temperature</b>
  maturation (8h mode): the schedule box no longer says <b>"To the fridge"</b> and now says
  <b>"Maturation start"</b>; the timing item replaces the generic text with <b>"follow the schedule
  time, but check the dough: its readiness matters more than the clock"</b>; and a <b>warning</b> was
  added that a warm room speeds up fermentation (this mode uses more yeast). The texts are generic
  until the 8h-mode numbers are validated in a real bake. Other modes are unchanged.

### v1.33.11 — Capture processes when the app comes back stable · 2026-11-05

- **v1.33.11** — Root cause of the error when tapping <b>OK</b> quickly on the camera: the app
  processed the photo <b>at the exact moment</b> Android was still restoring the WebView (unloaded
  while the camera was in front) and freeing the camera's memory — stacking peaks and crashing. That
  is why <b>waiting ~5 s</b> before OK worked. Now the app <b>doesn't process immediately</b>: it
  stores the photo, shows <b>"Processing photo…"</b> and only decodes/saves when the window becomes
  <b>visible/focused</b> again (<code>visibilitychange</code>/<code>pageshow</code>/<code>focus</code>
  events) plus a small grace period — automating what used to be a manual wait.

### v1.33.10 — No more double photo decoding · 2026-11-05

- **v1.33.10** — Tackles the real cause of the capture memory peak (Phase 1). The previous version
  still <b>decoded the full image twice</b> (once just to read dimensions). Now the dimensions are
  read <b>cheaply</b> (without painting the huge image onto a canvas) and the photo is decoded
  <b>only once, already at the reduced size</b>. The final conversion uses <code>toBlob</code>
  (smaller peak than <code>toDataURL</code>). Should greatly reduce the "out of memory" warning.
  <i>(The structural fix — storing photos in IndexedDB instead of base64 in localStorage — is left
  for a future Phase 2, recorded in the backlog.)</i>

### v1.33.9 — Less memory when processing the photo · 2026-11-05

- **v1.33.9** — Reduces the <b>peak memory</b> when processing the camera photo (which triggered
  Android's "out of memory" warning). Now, where supported, the image is <b>decoded already at the
  reduced size</b> (via <code>createImageBitmap</code> with resizing), instead of expanding the full
  photo in memory; if unsupported, it uses the previous method (safely). Price photos are also a bit
  <b>smaller</b> (max side 600 px). Applies to the log too. It doesn't fully remove the device
  limit, but greatly reduces how often it happens.

### v1.33.8 — Price capture: diagnostics and tolerance · 2026-11-05

- **v1.33.8** — The previous attempt didn't fix the capture that "saves nothing". The flow **no
  longer aborts silently** when the camera returns the file **without a type** (empty `image/*`,
  common on some Android) — the likely cause. Also, if it still fails, the alert now says **which
  stage** (read/decode/canvas/save/confirm) and the **real error**, and there is a **verification**
  that the photo actually persisted. Goal: capture the cause on the device.

### v1.33.7 — Fix: price capture didn't save · 2026-11-05

- **v1.33.7** — Fixes **quick price capture**, which took the photo but **saved nothing**. The
  cause was clearing the camera input's `value` **before** the file was read — on some Android
  WebViews that invalidated the image before compression. The input is now released **after** the
  processing finishes reading the photo.

### v1.33.6 — Help in sync (flow, Prices, color) · 2026-11-05

- **v1.33.6** — Help synced: the <b>"Getting started"</b> card now lists the tabs in the <b>real
  flow order</b> (Schedule → Recipe → Prep → Log) and mentions the support tabs, including the new
  <b>Prices</b> tab. The <b>"Usage tips"</b> card now mentions <b>Color</b> alongside
  theme/style/language/units.

### v1.33.5 — Delete photos from the price table (free space) · 2026-11-05

- **v1.33.5** — In the **price table**, you can now **delete the photo** while keeping the data: an
  **×** on the thumbnail removes that row's photo, and the **"Clear all photos"** button (at the
  bottom of the table) removes photos from **all reviewed entries** at once. The footer also shows
  **how many photos** there are and the **approximate space** they take, to help you decide. In all
  cases the typed data (date, market, product, brand, prices) is preserved — only the image
  (receipt) is removed. Rows without a photo show "—".

### v1.33.4 — Price capture: accurate counter and less memory · 2026-11-05

- **v1.33.4** — Fix in **price capture**: when storage filled up, the photo wasn't saved but the
  **visit counter still went up** (the quota error was swallowed). Saving is now **actually
  verified** — the counter only increments when the photo really persists; on failure it warns and
  **doesn't count**. Rapid consecutive captures are now **serialized** (prevents losing a photo to
  overwrite). To reduce the Android memory error while processing the camera photo, price photos are
  now **smaller** (receipt: max side 720 px, quality 0.6) and the canvas/image are released right
  after compressing.

### v1.33.3 — Edit/delete price table rows · 2026-11-05

- **v1.33.3** — The **price table** now has **edit** and **delete** buttons on each row. Edit sends
  the entry back to the **"To review"** card (with the full form) and scrolls to it; delete removes
  the entry (with confirmation). The buttons don't appear in print.

### v1.33.2 — Collapsible "Adjust production" card · 2026-11-05

- **v1.33.2** — The **"Adjust production"** card (pinned above the tabs) is now **collapsible**: tap
  the title to collapse/expand. It's **independent** from the tab cards — the "expand/collapse cards"
  buttons (per-tab and global) don't affect it. The state is saved on this device.

### v1.33.1 — Price table no longer overflows on mobile · 2026-11-05

- **v1.33.1** — Fix: the **price table** (7 columns) overflowed the screen width on mobile. It now
  sits in a **horizontally scrollable** container (scrolls inside the box, without pushing the
  page); product/brand can wrap to two lines and the filters shrink without overflowing.

### v1.33.0 — Prices tab (market prices) · 2026-11-05

- **v1.33.0** — New **Prices** tab (between Log and Reference) to log ingredient prices while
  shopping, in two moments:
  - **Quick capture** (at the market): the **Capture price** button just takes a photo of the tag
    and creates a **pending** entry with the **date filled automatically** — no typing. A
    **counter** shows how many photos were taken **this visit** ("End visit" resets it).
  - **To review** (at home): each pending photo becomes a form — **market**, **product**, **brand**
    and **price per unit and/or per kg**. Fields **autocomplete** from values already used. Tap the
    photo to enlarge.
  - **Price table**: the reviewed entries, with a **filter** by product/market, the **lowest price**
    highlighted per product, **export CSV** and **print** (table-only mode).
  - Photos are compressed and kept on the device (receipt) and **included in the full backup**.
  Help and README updated; new key `pizzaPrecosMercado`.

### v1.32.3 — Black system bar · 2026-11-05

- **v1.32.3** — System bar color changed to **black** (`#000000`) in both themes, in the manifest
  `theme_color` and the dynamic `<meta theme-color>`. **Reinstall the app** on Android so the system
  re-reads the manifest.

### v1.32.2 — System bar color (fix) · 2026-11-05

- **v1.32.2** — Fix for the previous attempt: `theme_color: "transparent"` is **invalid** in a PWA
  manifest and was **ignored** by Android, which fell back to an **orange** tint (the app's dominant
  color). Replaced with a **solid, valid** color: the system bar now uses **near-black** (`#17140f`)
  via the manifest `theme_color`, and the dynamic `<meta theme-color>` follows the theme background
  (light → beige; dark → near-black) where Android honors it. The bar is no longer orange.
  **Honest note:** on a PWA installed via Chrome there's no way to force a *truly translucent*
  navigation bar (real edge-to-edge) — that requires packaging as a native app/TWA (future Android
  plan). **Reinstall the app** on Android so the system re-reads the manifest.

### v1.32.1 — Edge-to-edge system bar (transparent) · 2026-11-05

- **v1.32.1** — On installed Android, the **system navigation bar** (back/home/recents) didn't
  follow the app and stayed **orange** in both themes — inherited from the manifest's fixed
  `theme_color`. The app now goes **edge-to-edge**: the bar is **transparent/translucent** and the
  app draws behind it, letting Android apply its default translucency (matches light and dark
  automatically, with no color of its own). The manifest `theme_color` and the `<meta theme-color>`
  are now **transparent**, and the content gained **safe-area** padding
  (`env(safe-area-inset-*)`) on the body and the tab bar so nothing hides behind the system bars.
  **On installed Android, reinstall the app** (Site settings → Clear & reset + reinstall) so the
  system re-reads the manifest.

### v1.32.0 — More colors + swatch picker · 2026-11-05

- **v1.32.0** — Three new **accent colors**: **Purple**, **Teal** and **Terracotta** (added to
  Orange/Blue/Gray/Green — now **7 total**). And the **Color** picker (Settings → Appearance) no
  longer uses text buttons: it's now **color swatches**, more compact and intuitive. The selected
  swatch gets a **ring**, and the **shape follows the style** (round in Classic, squared in Flat).
  Each swatch has a tooltip and accessible label with the color name (localized PT/EN). Since the
  **Teal** color leans green, its **success/ready** indicator also turns **amber** (as already
  happens with Green).

### v1.31.0 — Accent color (Orange/Blue/Gray/Green) · 2026-11-05

- **v1.31.0** — New **Color** control on the **Settings → Appearance** tab (right below *Theme*):
  switches the app's brand/action color (buttons, tabs, highlights, slider) between **Orange**
  (default), **Blue**, **Gray** and **Green**. Works alongside any **theme** (light/dark/auto) and
  **style** (Classic/Flat) — it changes only the accent color, not the shape. In the **Green**
  color, the **success/ready** indicator turns **amber** so it won't be confused with the brand.
  The browser bar color (theme-color) follows the chosen color in the light theme. Preference saved
  on the device (`pizzaCor`); default **Orange**.

### v1.30.0 — Per-mode fermentation phases · 2026-10-27

- **v1.30.0** — **3-step schedule flow:** (1) pick the **fermentation mode** (8h/24h/48h/53h) —
  it just marks the mode and adjusts the yeast; (2) set the **baking time**; (3) the app
  **computes the poolish start**. The mode buttons no longer set the date on their own (the time
  field next to them was removed), and "Poolish start" became a **computed** field (below the
  baking time). Each **mode** has its **own phases** (before all used the long cycle's): poolish
  and appretto fixed per mode; bulk maturation is the "rest" (more time = more cold maturation):
  - **8h:** poolish 2h · maturation ~3.5h **at room temperature** · appretto 2h.
  - **24h:** poolish 10h · maturation ~9.5h (fridge) · appretto 4h.
  - **48h:** poolish 15h · maturation ~28.5h (fridge) · appretto 4h.
  - **53h:** poolish 20h · maturation ~28.5h (fridge) · appretto 4h (validated cycle).
  In **8h** mode the step texts adapt: the **poolish** reads "at room temperature (no fridge)" and
  the **maturation** shows as **"room temperature"**. (The final-dough water stays **ice-cold** in
  every mode — the Halo Core heats the dough while kneading.) **Alerts** now respect each mode (no more false "short maturation" warnings in the fast modes). When avoiding
  awkward hours, only **maturation** stretches (poolish/appretto stay fixed). Values to calibrate
  in practice.

### v1.29.0 — Fermentation modes in the Schedule · 2026-10-26

- **v1.29.0** — The Schedule shortcuts are now **fermentation modes** (total maturation time):
  **8h · 24h · 48h · 53h**. Picking one:
  - sets the **baking** day (today + the time, rounded to days, at **19:00**) and **fills in the
    poolish start** by backing off the mode's time;
  - **adjusts the yeast** to the time — shorter means more yeast (reference: 8h ≈ 0.60% · 24h ≈
    0.20% · 48h ≈ 0.12% · 53h ≈ 0.10% of flour; always with poolish, split between poolish and
    final dough as usual);
  - if the **final dough** would fall in awkward hours (22:00–05:00), the start is **nudged** to
    avoid the middle of the night (total time becomes approximate; baking stays at 19:00).
  The shortcuts label changed from "Bake" to **"Maturation"**. A note in the ingredients table
  shows the active mode and resulting yeast. **Yeast values are reference — calibrate with your
  bake log.** The mode is saved (`pizzaFermModo`), default 53h.

### v1.28.1 — Long durations in days and hours · 2026-10-26

- **v1.28.1** — In the schedule's **"Next"** strip (and other durations), times **over 72h** are
  now shown as **"N days and XhYY"** (e.g. "3 days and 8h30") instead of a large hour count. Up to
  72h it stays in the hours format. Bilingual.

### v1.28.0 — Haptic tap when completing steps · 2026-10-26

- **v1.28.0** — A **short vibration tap** confirms when you mark a step as done — both in the
  **schedule checklist** and when advancing a step in **hands-on mode**. It's a light single pulse
  (quite different from the strong timer-alarm vibration, which already existed). Only on devices
  that support vibration.

### v1.27.1 — Light logo when printing · 2026-10-26

- **v1.27.1** — When **printing**, the logo now always uses the **light-background** version — in
  dark theme the black logo looked odd on white paper. It swaps on `beforeprint` and reverts on
  `afterprint` (covers Ctrl+P and the print buttons).

### v1.27.0 — Tabs in flow order · 2026-10-26

- **v1.27.0** — The tabs were **reordered to follow the real bake flow**: **Schedule → Recipe →
  Prep → Log** (· Reference · Help · Settings). Planning the date (Schedule) is the start of
  everything, so it's now the **first tab** and the app **opens on it by default**. The Settings
  toggle became **"Always start on the Schedule tab"**. "Print everything" still has the recipe
  sheet on page 1 and the schedule on page 2.

### v1.26.0 — Reference tab index · 2026-10-26

- **v1.26.0** — The **Reference** tab now has a **shortcut index** (chips) at the top: Flours ·
  Flour & hydration · Toppings · Speeds · Glossary · Troubleshooting. Tapping a chip **opens the
  matching card and scrolls to it**, no more hunting by scrolling. Hidden when printing.

### v1.25.0 — Welcome card + schedule tweak · 2026-10-26

- **v1.25.0** — New **welcome card** on first launch: explains the tab flow (Schedule → Recipe →
  Prep → Log) and the "Hands-on" button. It includes a **flag language switcher (PT/EN)** right at
  the top, so you can change the language on the very first open without going to Settings. It's
  dismissible ("Got it" hides it for good) and can be **reviewed** via the "↻ Review welcome" link
  in *Help → About*. Preference in `pizzaOnboardingVisto`.
- On the **Schedule**, manually changing the **baking time** now **repositions the poolish start
  automatically** (same rule as the Today/Tomorrow/Day-after shortcuts); editing the start remains
  a manual fine-tune.

### v1.24.0 — "Hands-on" resumes where you left off · 2026-10-26

- **v1.24.0** — The **"hands-on"** mode now **remembers the bake's progress**: on reopen it
  returns to the step you were on (instead of always starting at the poolish) and **marks
  completed steps** ("✓ Done" badge + a counter in the footer). A **"↺ Restart"** button at the
  top clears the progress for a new bake (the mode also restarts on its own if the last one was
  fully completed). Progress is saved on this device (`pizzaMnm`). Bilingual.

### v1.23.0 — Schedule date shortcuts · 2026-10-26

- **v1.23.0** — New **shortcuts** at the top of the schedule: **Bake Today · Tomorrow · Day after**
  + a **time** (default 19:00). One tap sets the baking date and **fills in the poolish start
  automatically** (backing off the standard ~53h duration), saving the 8 selects in the common
  case. The detailed fields (start/bake) are still there for fine-tuning, and editing them clears
  the shortcut. Bilingual.

### v1.22.0 — "Next step" button · 2026-10-26

- **v1.22.0** — A discreet button at the bottom of each flow tab gives a bake a **guided thread**,
  in the real order: **Schedule → Recipe → Prep → Log**. On the Log, the button becomes **"New
  bake: Schedule"**, closing the loop for the next one. The reference tabs (Reference, Help,
  Settings) don't have the button. It doesn't show when printing.

### v1.21.1 — People estimator layout · 2026-10-26

- **v1.21.1** — In the people estimator, the appetite buttons moved to their **own row** below the
  "People" field, with an **"Appetite"** label in front — clearer and roomier on mobile.

### v1.21.0 — Pizzas by number of people · 2026-10-26

- **v1.21.0** — New **people estimator** at the top of the batch card (Recipe tab): enter how
  many **people** and the **appetite** (Light · Normal · Hungry) and the app suggests the number
  of **pizzas**, filling the existing control (ingredients, sauce, shopping list and cost
  recalculate from it). The per-person factor is **Light = 0.5 · Normal = 0.7 · Hungry = 1.0**
  pizza. The pizzas slider stays editable by hand. People + appetite are saved on the device
  (`pizzaPessoas`). Bilingual.

### v1.20.0 — Resume the last tab · 2026-10-26

- **v1.20.0** — The app now **reopens on the last tab** you were using instead of always going
  back to Recipe — great for picking up where you left off mid-bake (even more so with the timers
  that already persist). The tab is remembered on this device (`pizzaAbaAtiva`). If you prefer the
  old behavior, there's a new **"Always start on the Recipe tab"** switch in the *Data & layout*
  card on the Settings tab (off by default).

### v1.19.1 — Baking status tweak · 2026-10-26

- **v1.19.1** — In the baking status, removed the seconds counter from the "Baking…" text (the
  big clock right above already shows the time) and rounded the seconds to whole numbers in the
  "sweet spot" and "past 140 s" messages (with clock-based counting they were showing decimals,
  e.g. "20.005s").

### v1.19.0 — Timers that don't get lost · 2026-10-26

- **v1.19.0** — The three timers (mixing, preheat and baking) now **survive locking the screen,
  switching apps or reloading the page**. Time is now counted by the **real clock** (not an
  in-memory counter): when you return to the app the remaining time is correct, and the **alarm
  fires even if the step ended while the app was in the background**. The timer state is saved on
  this device (`pizzaTimers` key) and re-evaluated on reopen and when the app comes back to the
  foreground. Note: by browser policy, the alarm **sound** only resumes after the first tap on
  the screen; the vibration, notification and visual highlight show up right away.

### v1.18.0 — Flat visual style · 2026-10-26

- **v1.18.0** — New **visual style** selector on the Settings tab (Appearance card, below the
  theme): **Classic** (the original, rounded look — default) or **Flat** (cleaner and more
  sober: straight lines, flat buttons and cards, no shadows, tabs with an underline indicator).
  It only changes the "shape" — the light/dark color palette is the same in both styles. The
  preference is saved on this device and is included in the full backup.

### v1.17.1 — Advanced mode fix on import · 2026-09-29

- **v1.17.1** — Fix: restoring a backup no longer turns off advanced mode (it's a device
  preference and is now preserved across imports). Before, importing a backup made without advanced
  mode caused the "Fetch online backups" option to disappear.

### v1.17.0 — Online backup + timestamped name · 2026-09-29

- **v1.17.0** — Backup file names now include **date and time**
  (`pizzacalc-backup-YYYY-MM-DD_HH-MM-SS.json`), so same-day backups don't overwrite each other.
  Added an **advanced feature** (opt-in) to **import a backup from an online repository**: it lists
  the available backups and lets you pick one to restore. Importing overwrites the device data
  (with confirmation).

### v1.16.1 — Buttons keep text on mobile · 2026-09-29

- **v1.16.1** — On mobile, the data buttons now show icon **+ text** (previously icon only): Log a
  bake, Export, Import (Log), Export/Import all (Backup and Data), Add to calendar, Reset cards
  layout and Download APK. The log's "Export / share" button is now just **"Export"**.

### v1.16.0 — APK download · 2026-09-29

- **v1.16.0** — New **"Android app"** card on the Settings tab (below "Data & layout") with a
  button to **download the APK** and install the app on Android. The service worker does not cache
  the `.apk` (avoids storing the large binary on the device).

### v1.15.2 — Theme-aware logo · 2026-09-29

- **v1.15.2** — The header logo now follows the theme: a black version (`icon-512_black.png`) in
  dark mode (manual or automatic) and the standard version in light mode.

### v1.15.1 — Help updated · 2026-09-29

- **v1.15.1** — Fix: the **Help** tab was out of date. Added the missing **"Settings tab"** card
  and updated the Schedule (the "now" marker), Log (1–5 rating, sort/filter, compare), Reference
  (Flour and hydration) and Tips (theme/language/units now live on the Settings tab) cards.

### v1.15.0 — Metric/Imperial units · 2026-09-29

- **v1.15.0** — New **units** selector on the Settings tab (below language): switches the whole
  display between **Metric** (grams, °C) and **Imperial** (ounces/pounds, °F). Weights in oz and
  total dough in lb; temperatures in °F, including the water card fields (which now accept °F
  input). Internal calculations and stored data stay in grams and °C — only the display and input
  change. Preference saved.

### v1.14.0 — Schedule: "now" marker · 2026-09-29

- **v1.14.1** — Fix: an initialization error (variable accessed before its declaration) broke the
  app's load after v1.14.0, leaving buttons and features unresponsive. Boot restored.
- **v1.14.0** — The schedule gained a **"now"** marker: a band at the top shows which stage you're
  in by the clock and the next action (with time remaining), and the current stage is highlighted
  with a "Now" badge. It self-updates (every 30 s) while the card is open; no notification. It also
  shows "production complete" after the baking time.

### v1.13.0 — Log: rating, filter/sort and comparison · 2026-09-29

- **v1.13.0** — The bake log gained three features: a **1–5 star rating** per bake; **sort**
  (newest / oldest / best rating) and **filter** (all / favorites only) for the list; and a
  **compare** mode showing two bakes side by side in a table (production, temperatures, dough,
  oven, friction and notes). The rating is included in export/import.

### v1.12.0 — Flour and hydration tables · 2026-09-29

- **v1.12.2** — "Flour and hydration" card moved to right below the "Flours" card (groups the flour
  references).
- **v1.12.1** — Fix: the wide "Flour & dough: examples" table now scrolls horizontally on mobile
  instead of overflowing the screen width.
- **v1.12.0** — **"Flour and hydration" card** on the Reference tab (below the Speed table): four
  reference tables — protein → hydration, strength (W) → hydration, volume increase during bulk
  (puntata), and product examples (W/hydration/rest/structure). Static, bilingual, indicative
  values. (Source: tables in `support/tables/`.)

### v1.11.x — Preferences, refinements and refactor · 2026-09-29

- **v1.11.25** — "About" card: `© 2026`, version, `Ooni® Halo Core™` and `Fornetto® Slim™` in bold.
- **v1.11.24** — "About" card: two thin dashed separators between text blocks.
- **v1.11.23** — Fix: stopping the alarm in the **mixing guide** resets the step to its initial state.
- **v1.11.22** — Fix: the **oven timers**' stop-alarm button via the `onclick` property (fixes the
  click that restarted the timer).
- **v1.11.21** — Stopping the **oven timers**' alarm returns to the initial state; removes the
  duplicated bell emoji from the button (SVG icon only).
- **v1.11.20** — Refactor: common parts of both oven timers consolidated into helpers.
- **v1.11.19** — Refactor: `localStorage` access centralized into helpers
  (`lsGet`/`lsSet`/`lsGetJSON`/`lsSetJSON`).
- **v1.11.18** — Refactor: `toggle*` functions unified into `toggleCard`; removes orphan CSS, icons
  and i18n.
- **v1.11.1–v1.11.17** — Header, footer, "About" card and Settings tab layout tweaks (grouped in the
  same batch as v1.11.0).
- **v1.11.0** — **"Settings" tab (7th tab).** Gathers preferences: **Appearance** (theme
  auto/light/dark + language PT/EN, moved from the header), **Prep** (yeast-by-temperature),
  **Schedule notifications** and **Data & layout** (backup shortcut + reset cards layout). The
  header kept only "Hands-on" and "Keep screen on".

### v1.10.x — Light/dark/automatic theme · 2026-09-28

- **v1.10.2** — Final footer and "About" card tweaks; dynamic `theme-color`.
- **v1.10.0** — **Light/dark/automatic theme.** Three states via `data-tema`; automatic follows the
  system in real time; preference saved. Colors refactored into semantic variables (light kept
  identical) + dark palette (warm graphite, orange/green preserved).

### v1.9.x — Adjustable poolish fraction + fixes · 2026-09-28

- **v1.9.12** — Notifications via service worker (`showNotification`) to work in the installed PWA +
  vibration; `notificationclick` handler.
- **v1.9.11** — Duplicate-flour warning shortened to "Duplicate name"; cells top-aligned.
- **v1.9.10** — Fixes the freeze on duplicate-flour validation (non-modal feedback, no focus loop;
  clears the duplicate name on blur; highlights already-saved duplicates).
- **v1.9.9** — Duplicate flour name returns focus to the field (keeps the text) instead of clearing.
- **v1.9.8** — Blocks duplicate flour name (validates on blur, warns and clears).
- **v1.9.7** — Changing a control clears the profile selection (back to "- select a profile -").
- **v1.9.6** — Confirms before overwriting a same-name profile (prevents accidental loss).
- **v1.9.5** — Includes the poolish fraction in saved profiles (old profiles assume 45%).
- **v1.9.4** — Moves "Crust style" out of the controls grid (full width).
- **v1.9.3** — Desktop: controls in 2 columns (pizzas/weight · hydration/poolish); crust styles on a
  single line.
- **v1.9.2** — Removes "(of the water)" from the poolish slider label.
- **v1.9.1** — 45% subtitle, poolish slider below hydration, default recipe resets poolish = 45%.
- **v1.9.0** — **Adjustable poolish fraction (45–100% of the water).** 4th production control; 1:1
  poolish with proportional yeast. Concept fix: the old "30%" was ~45% of the water.

### v1.8.x — Timer alerts on the watch + trademarks · 2026-09-28

- **v1.8.3** — `Fornetto® Slim™` in the trademarks note (About card) and footer.
- **v1.8.2** — `Ooni® Halo Core™` in the trademarks note (About card) and footer.
- **v1.8.1** — Friendlier "About" card text (PT/EN, with emojis).
- **v1.8.0** — **Timer alerts** mirrored on the smartwatch: when timers end (mixing, oven preheated,
  sweet spot and baking limit), besides the sound the app vibrates and notifies.

### v1.7.x — Schedule notifications · 2026-09-28

- **v1.7.1** — "Enable notifications" and "Notify before" labels on the same line as the buttons.
- **v1.7.0** — **Schedule notifications.** Browser notifications per stage (with a configurable lead
  reminder) + `.ics` export to the calendar/smartwatch (works with the app closed).

### v1.6.x — Toppings: expand/collapse · 2026-09-25

- **v1.6.1** — Aligns the toppings expand/collapse button to the standard of the others.
- **v1.6.0** — "Expand all / Collapse all" button in the toppings library.

### v1.5.x — Toppings library · 2026-09-25

- **v1.5.3** — Toppings ordered alphabetically per language.
- **v1.5.2** — Removes tomato slices from Mozzarella and Margherita.
- **v1.5.1** — Toppings revised: 11 combinations in the defined order, assembly by sequence.
- **v1.5.0** — **Toppings / combinations library** (static card on the Reference tab).

### v1.4.x — Assisted hydration · 2026-09-25

- **v1.4.3** — More space between the hydration value and the crust style.
- **v1.4.2** — Crust style buttons in feminine form in PT (Equilibrada/Macia).
- **v1.4.1** — "Crust style" label and adjusted notes (feminine in PT).
- **v1.4.0** — **Assisted hydration.** Styles (crispy/balanced/soft/canotto) move the slider to a
  suggested hydration, adjusted by room temperature.

### v1.3.x — Sauce: oregano and pepper in grams · 2026-09-25

- **v1.3.0** — Sauce oregano and pepper in grams (scale with pizzas); sauce table without
  cans/spoons correlation.

### v1.2.x — Quantified sauce (first numbered version) · 2026-09-25

- **v1.2.0** — **Salt and olive oil quantified in the sauce** (scale with the number of pizzas).

### App foundation (before numeric versioning) · 2026-08-21 to 2026-09-25

> Construction commits, with no version number. They make up the PizzaCalc core:

- **2026-08-21 to 09-11** — Prototype: Neapolitan pizza guide, schedule (v1/v2/v3), dough
  calculator, interactive/planned schedule with print modes, PWA (`index.html`, start_url, cache).
- **2026-09-21 to 09-24** — App core: tools (Halo Core mixing with timers, DDT, Fornetto Slim oven
  guide, bowl load, profiles, Wake Lock); bake log (real friction, favorites, "Repeat", photo
  gallery with lightbox, SVG Insights, flour database/blend); cost per pizza + price history;
  yeast-by-temperature (Q10); contextual tips; tab navigation + "PizzaCalc" rebranding; button
  icons (3 phases); glossary; troubleshooting; shopping list; "Help" tab; hands-on mode tied to the
  schedule; expand/collapse cards; Android splash/icons.
- **2026-09-25** — Folder reorganization (`app_web` / `app_android` / `support`); standalone version
  dropped; Android setup (TWA/APK).

---

*Feito para pizzaiolos caseiros · Made for home pizzaioli. 🍕*
