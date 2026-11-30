# InvFlow: plano para refazer do zero

Versão 1.1, 25/11/2026 (inclui respostas do usuário às dúvidas 1, 2 e 4). Fase de planejamento. A construção será feita depois, uma etapa por vez (seção 9).

Convenção: **[S]** marca uma suposição minha que ainda não foi confirmada pelo usuário. As dúvidas que só o usuário pode responder estão na seção 10.

---

## 1. Objetivo e princípios

App web para o time de inventário (1 armazém, cerca de 11 pessoas) registrar, acompanhar e ser lembrado das atividades, com visibilidade total para o gestor e um módulo próprio para o EMB-23.

Princípios que decidem empates:

1. **Pouco atrito.** Criar uma demanda leva no máximo 3 campos e 10 segundos. Iniciar e concluir é um toque.
2. **Aviso só quando ajuda.** Um aviso precisa pedir uma ação ("Iniciei?", "EMB atrasado, cobrar"). E-mails são agrupados por pessoa em vez de um por evento.
3. **Exceções primeiro.** O gestor vê primeiro o que está atrasado, bloqueado ou não iniciado; o que está normal fica um clique abaixo.
4. **Código separado em camadas.** Lógica pura (sem tela e sem banco), acesso a dados e interface ficam em pastas diferentes, para que cada etapa mexa em poucos arquivos e a lógica tenha testes.

O que **não** entra: SKU e quantidade nas tarefas, integração direta com o WMS (só colar relatório no EMB-23), app nativo de celular (o site é feito para PC e se adapta ao celular).

---

## 2. Arquitetura

| Peça | Escolha | Por quê |
|---|---|---|
| Interface | Site estático no **GitHub Pages**, HTML + CSS + JavaScript em módulos ES, **sem etapa de build** | Nada para instalar nem compilar; qualquer sessão edita e publica. |
| Banco, login, tempo real, arquivos | **Supabase** (Postgres, Auth, Realtime, Storage) | Plano gratuito cobre o volume; regras de acesso no próprio banco (RLS). |
| Agendamentos | **pg_cron** dentro do Supabase | Roda lembretes, recorrências e relatórios sem PC ligado. |
| Envio de e-mail | **Power Automate** lendo uma fila no banco (plano A); "carteiro" em PowerShell num PC da empresa (plano B) | Remetente fica sendo uma conta Andreani; o Supabase não precisa de SMTP. |
| Bibliotecas no navegador | `@supabase/supabase-js` v2, `qrcode` e `JsBarcode`, carregadas de CDN com versão fixa | Sem build, sem `node_modules` no site. |
| Testes | `node --test` só para a pasta `src/logica/`; script SQL de testes de RLS | Lógica pura é onde mora o risco; não exige framework. |

Fuso: tudo gravado como `timestamptz` e exibido em `America/Sao_Paulo`. O Brasil não tem horário de verão desde 2019, então 08h30 de Brasília = 11h30 UTC no pg_cron **[S]**.

Segurança: a chave pública (anon/publishable) do Supabase fica no site e é segura porque todo acesso passa pelas regras RLS. A chave de serviço **nunca** vai para o site; só existe como segredo da Edge Function. O Power Automate usa um segredo próprio, de uso exclusivo para a fila de e-mail.

Limites do plano gratuito a observar: 500 MB de banco, 1 GB de Storage (PDFs do EMB: ~70/mês × ~300 KB ≈ 250 MB/ano **[S]**), projeto pausa após 7 dias sem uso (o Power Automate consultando a cada 5 min evita isso).

---

## 3. Estrutura de pastas (repositório)

```
invflow/
├─ index.html                 # casca única; carrega src/main.js
├─ src/
│  ├─ main.js                 # inicia login, roteador e tempo real
│  ├─ config.js               # URL do Supabase + chave pública (sem segredo)
│  ├─ roteador.js             # rotas por hash: #/minhas, #/equipe, #/painel, #/emb ...
│  ├─ logica/                 # PURO: sem DOM, sem Supabase. Tudo testado.
│  │  ├─ datas.js             # fuso, "hoje", D-X, formatação pt-BR
│  │  ├─ status.js            # transições permitidas, atraso, duração
│  │  ├─ lembretes.js         # quais avisos D-X cabem a uma tarefa
│  │  ├─ recorrencia.js       # próximas ocorrências de uma regra
│  │  ├─ email.js             # monta mailto e .eml (assunto, corpo, grupos)
│  │  ├─ painel.js            # agrega números do painel a partir de listas
│  │  └─ emb/
│  │     ├─ posicao.js        # F050071B -> F05-007-1B
│  │     ├─ importar-wms.js   # texto colado -> itens
│  │     ├─ adequacao.js      # regra "SAL"
│  │     └─ dividir.js        # uma lista -> vários EMBs
│  ├─ dados/                  # ÚNICO lugar que fala com o Supabase
│  │  ├─ cliente.js           # createClient
│  │  ├─ sessao.js            # login, logout, perfil atual
│  │  ├─ pessoas.js
│  │  ├─ catalogos.js         # tipos de atividade e clientes
│  │  ├─ tarefas.js
│  │  ├─ recorrencias.js
│  │  ├─ avisos.js            # sino do app (leitura, marcar como lido)
│  │  ├─ emb.js
│  │  └─ tempo-real.js        # assinaturas Realtime
│  ├─ interface/
│  │  ├─ componentes/         # busca-com-criar.js, cartao-tarefa.js, modal.js, sino.js, aviso-toast.js
│  │  └─ telas/               # login.js, minhas.js, equipe.js, tarefa-detalhe.js, nova-tarefa.js,
│  │                          # painel.js, cadastros.js, perfil.js, emb-lista.js, emb-form.js,
│  │                          # emb-imprimir.js, emb-baixa.js
│  └─ estilos/
│     ├─ base.css             # cores, tipografia, tema claro/escuro
│     ├─ componentes.css
│     └─ imprimir-emb.css     # @media print do formulário SGQ
├─ supabase/
│  ├─ migrations/             # 001_pessoas.sql, 002_catalogos.sql, ... (uma por etapa)
│  ├─ tests/rls.sql           # testes das regras de acesso
│  ├─ seed.sql                # tipos iniciais, configurações
│  └─ functions/
│     └─ fila-email/index.ts  # Edge Function usada pelos dois carteiros
├─ carteiro/                  # plano B, só se o Power Automate falhar
│  ├─ carteiro.ps1
│  └─ LEIAME.md
├─ tests/logica/*.test.js     # node --test
├─ docs/
│  ├─ power-automate.md       # passo a passo do fluxo
│  ├─ implantacao.md          # como criar projeto, publicar, convidar pessoas
│  └─ decisoes.md             # registro curto de decisões
├─ .github/workflows/pages.yml  # publica no GitHub Pages a cada push na main
└─ README.md
```

Regra para quem constrói: **telas nunca importam o Supabase diretamente** (só `dados/`), e **`logica/` nunca importa `dados/` nem `interface/`**.

---

## 4. Papéis e regras de acesso

Dois papéis: **gestor** e **colaborador**. Todos fazem login com e-mail Andreani e senha **[S]**.

| Ação | Colaborador | Gestor |
|---|---|---|
| Ver todas as tarefas e EMBs | Sim (time pequeno, transparência) **[S]** | Sim |
| Criar tarefa | Sim, e precisa estar entre os responsáveis **[S]**; pode incluir colegas | Sim, para qualquer pessoa |
| Mudar status (Iniciei, Concluí, Bloquear) | Se for responsável | Sempre |
| Editar dados da tarefa | Se criou ou é responsável | Sempre |
| Cancelar tarefa | Se criou | Sempre |
| Excluir de verdade | Não (só cancelar) | Não (só cancelar), para manter o histórico |
| Criar tipo ou cliente na hora | Sim | Sim |
| Renomear, juntar ou arquivar tipo/cliente | Não | Sim |
| Recorrências | Criar as próprias | Todas |
| Painel do gestor e relatórios | Não | Sim |
| Pessoas e papéis | Não | Sim |
| EMB-23: criar, imprimir, dar baixa | Sim | Sim |
| EMB-23: cancelar | Se criou | Sempre |

Implementação: função SQL `eh_gestor()` (lê `pessoas.papel` do usuário logado, `security definer`) usada nas políticas RLS. Pessoa com `ativo = false` não passa em nenhuma política.

---

## 5. Modelo de dados (Postgres)

Nomes em português, sem acento, `snake_case`. Toda tabela tem `criado_em timestamptz default now()`.

### 5.1 Pessoas e configuração

**pessoas**: `id uuid` (= `auth.users.id`), `nome`, `email`, `papel` (`gestor`|`colaborador`), `ativo bool`, `recebe_email bool default true`.

**configuracoes** (uma linha): `hora_relatorio_manha` (08:30), `hora_relatorio_tarde` (17:30), `hora_lembretes` (07:30 **[S]**), `email_copia_emb` (`inventario1@...`), `prazo_emb_horas` (24), `url_app`.

**grupos_email**: `id`, `nome`, `emails text[]`. Substitui os `.txt` da pasta `Grupos\`.

### 5.2 Catálogos

**tipos_atividade** e **clientes**: `id`, `nome`, `nome_busca` (minúsculo e sem acento, `unique`), `ativo`, `criado_por`. O `unique` em `nome_busca` impede "Abbott" e "ABBOTT" duplicados quando alguém cria na hora.

Semente de tipos: Inventários diários; Inventários programados; Auditorias; EMB-23; Inventários geográficos; Posições vazias; Validação das sobras.

### 5.3 Tarefas

**tarefas**
| Campo | Observação |
|---|---|
| `id bigint` | identidade |
| `origem` | `programada` ou `demanda` |
| `tipo_id` | obrigatório |
| `cliente_id` | obrigatório |
| `local text` | opcional (rua, área, texto livre) |
| `descricao text` | opcional; título exibido = tipo + cliente + local |
| `prazo timestamptz` | obrigatório; demanda nasce com "hoje 17h30" **[S]** |
| `status` | `a_fazer`, `em_andamento`, `bloqueada`, `concluida`, `cancelada` |
| `motivo_bloqueio text` | obrigatório quando bloqueada |
| `iniciada_em`, `concluida_em` | gravados pelos botões Iniciei e Concluí |
| `iniciada_por`, `concluida_por` | quem apertou |
| `lembrar_dias_antes int` | `check (>= 2)`, padrão 2; só programadas |
| `recorrencia_id`, `ocorrencia_data date` | `unique (recorrencia_id, ocorrencia_data)` impede ocorrência duplicada |
| `email_assunto text` | opcional, para demanda que chegou por e-mail |
| `criado_por`, `atualizado_em` | |

**tarefa_responsaveis**: `(tarefa_id, pessoa_id)` chave composta. Pelo menos um por tarefa (validado em função de criação).

**tarefa_eventos** (histórico, só inserção): `tarefa_id`, `pessoa_id`, `evento` (`criada`, `iniciada`, `concluida`, `bloqueada`, `desbloqueada`, `reaberta`, `editada`, `responsavel_incluido`, `cancelada`), `detalhe jsonb`, `em`. Preenchido por trigger, nunca pela tela.

Transições de status permitidas (em `logica/status.js` e repetidas em trigger SQL):
- a_fazer → em_andamento (Iniciei), bloqueada, cancelada
- em_andamento → concluida (Concluí), bloqueada
- bloqueada → em_andamento, a_fazer
- concluida → em_andamento (Reabrir, limpa `concluida_em`)

"Atrasada" não é um status: é calculada (`prazo < agora` e status aberto). Assim não precisa de rotina para virar status.

### 5.4 Recorrências

**recorrencias**: `id`, modelo da tarefa (`tipo_id`, `cliente_id`, `local`, `descricao`, `responsaveis uuid[]`, `lembrar_dias_antes`, `hora_prazo time`), regra (`frequencia`: `diaria_util` | `semanal` | `mensal`; `dias_semana int[]`; `dia_mes int`), `inicio date`, `fim date null`, `ativo`, `criado_por`.

Cada ocorrência vira uma tarefa nova com `origem = programada`. A tarefa é criada com antecedência igual a `lembrar_dias_antes` (para os lembretes funcionarem). Editar a recorrência vale para as ocorrências ainda não criadas.

### 5.5 Fila de avisos (serve ao app, ao Power Automate e ao carteiro)

**avisos**
| Campo | Observação |
|---|---|
| `id bigint` | |
| `canal` | `app` ou `email` |
| `pessoa_id` | destinatário com login (pode ser nulo para e-mail externo) |
| `para text[]`, `cc text[]` | só e-mail |
| `tipo` | `lembrete`, `hora_de_iniciar`, `atribuida`, `emb_atrasado`, `relatorio_manha`, `relatorio_tarde`, `teste` |
| `titulo`, `corpo` | app: texto curto; e-mail: assunto e HTML |
| `link` | rota no app (ex. `#/tarefa/123`) |
| `ref_tabela`, `ref_id` | tarefa ou EMB relacionado |
| `chave unique` | evita duplicar, ex. `lembrete:123:2026-11-27:pessoa` |
| `status` | `pendente`, `enviando`, `enviado`, `erro`, `lido` |
| `tentativas int`, `erro text` | |
| `reservado_ate timestamptz` | trava de envio |
| `enviado_em`, `lido_em` | |

Como os dois carteiros usam a fila:
1. `POST /functions/v1/fila-email/pegar` com cabeçalho `x-carteiro-chave`. Devolve até 20 avisos `canal = email` e `status = pendente` (ou `enviando` com `reservado_ate` vencido), marcando `enviando` e `reservado_ate = agora + 10 min`. Usa `for update skip locked`, então nunca entrega o mesmo aviso a dois carteiros.
2. Carteiro envia pelo Outlook.
3. `POST /functions/v1/fila-email/confirmar` com `{id, ok, erro}`. `ok` → `enviado`; falha → volta a `pendente` com `tentativas + 1`; na 5ª falha → `erro` e aparece no painel do gestor.

### 5.6 EMB-23

**emb23**
| Campo | Observação |
|---|---|
| `numero int` | de uma `sequence` própria; exibido como **E-00123** (5 dígitos fixos) |
| `cliente_id` | do mesmo catálogo de clientes |
| `motivo`, `solicitante`, `departamento` | texto (motivo pode virar catálogo depois) |
| `resp_sistemica`, `resp_fisica`, `resp_operacional` | texto, como no formulário |
| `resp_cobranca_id` | contato de **contatos_cobranca** que recebe os alertas após 24h; obrigatório na criação. Não tem login no app, só recebe e-mail (decisão do usuário, 25/11) |
| `status` | `aguardando_retorno`, `adequacao`, `retornado`, `cancelado` |
| `prazo_retorno` | `criado_em + 24h` (de `configuracoes`) |
| `retornado_em`, `recebido_por` | gravados na baixa |
| `pdf_caminho` | arquivo no bucket privado `emb23-escaneados` |
| `id_legado text` | ID antigo de 9 a 11 dígitos, só para migração e busca |
| `criado_por` | |

**contatos_cobranca**: `id`, `nome`, `email`, `nome_busca unique`, `ativo`, `criado_por`. Catálogo com criação na hora, como Tipo e Cliente: digita o nome e, se não existir, "Criar 'nome'" pede também o e-mail. Qualquer pessoa ativa cria; só gestor edita ou arquiva.

**emb23_itens**: `emb_id`, `ordem`, origem (`posicao`, `status`), produto (`sku`, `lote`, `serie`, `quantidade numeric`, `remessa_nfd`, `categoria`), destino (`posicao`, `status`), `obs`.

Regra de adequação: ao salvar, se alguma posição de origem ou destino contém "SAL", o status nasce `adequacao` e não gera cobrança. Fica em `logica/emb/adequacao.js` e é repetida em trigger para garantir.

---

## 6. Telas e fluxos

Pensado primeiro para o **PC**, que é onde o time usa (decisão do usuário, 25/11). O layout também se adapta ao celular, sem custo extra: uma coluna, botões com pelo menos 44 px e janela de nova tarefa em tela cheia abaixo de 700 px de largura. Barra superior com sino de avisos e botão grande **+ Nova**.

### 6.1 Login
E-mail e senha. "Esqueci a senha" usa o fluxo padrão do Supabase. O primeiro gestor é criado no painel do Supabase durante a implantação; os demais são convidados pela tela Pessoas.

### 6.2 Minhas tarefas (tela inicial do colaborador)
Três blocos, nesta ordem:
1. **Agora**: tarefas em andamento, com "desde 09h12" e botão **Concluí**.
2. **Hoje**: a fazer com prazo hoje e atrasadas (selo vermelho), com botão **Iniciei**.
3. **Próximos dias**: programadas dos próximos 7 dias, compactas.

Cada cartão: tipo, cliente, local, prazo, responsáveis (iniciais), e menu "…" com Bloquear (pede motivo), Editar, Gerar e-mail. Concluídas de hoje ficam num bloco recolhido no fim.

### 6.3 Nova tarefa (janela rápida)
Duas abas no topo: **Demanda** (padrão) e **Programada**.
- Demanda: Tipo, Cliente, Prazo (padrão hoje 17h30), Responsáveis (padrão: eu), Local e Assunto do e-mail opcionais. Botão "Criar e iniciar agora" além de "Criar".
- Programada: os mesmos campos, mais data/hora, "Me lembre __ dias antes" (mínimo 2) e "Repetir" (não repete / dias úteis / semanal com dias / mensal com dia).

Campo **Tipo** e **Cliente** usam o componente *busca com criar*: digita, filtra sem diferenciar acento e maiúscula, e quando não há igual mostra **Criar "texto"** como última opção. Enter escolhe o primeiro resultado.

### 6.4 Equipe
Lista de todas as tarefas abertas com filtros simples (pessoa, tipo, cliente, status, "só atrasadas") e busca. Agrupada por pessoa por padrão.

### 6.5 Detalhe da tarefa
Dados, responsáveis, linha do tempo (de `tarefa_eventos`, ex. "Iniciada por Ana às 09h12"), duração (início → fim), botões de status e **Gerar e-mail**.

### 6.6 Gerar e-mail
Abre o Outlook com assunto e corpo preenchidos para a pessoa revisar.
- Padrão: link `mailto:` (funciona em qualquer Outlook). Assunto "[InvFlow] Tipo, Cliente, dd/mm"; corpo com status, local, prazo, início/fim e link da tarefa.
- Destinatários: escolher um grupo de e-mail ou deixar em branco.
- Para o EMB-23, que precisa do anexo, opção **Baixar .eml** com cabeçalho `X-Unsent: 1`, que o Outlook abre como rascunho com anexo **[S]** (funciona no Outlook clássico; no novo Outlook precisa testar).

### 6.7 Sino de avisos
Lista dos avisos `canal = app` da pessoa, mais novos primeiro, com ação direta: "Inventário programado ABBOTT começa hoje. **Iniciei**". Chegam em tempo real (Realtime) e mostram um toast. Clicar marca como lido.

### 6.8 Painel do gestor
Uma tela, sem rolagem no PC, nesta ordem. Justificativa: o gestor abre para saber "onde preciso agir" e "o time está andando?". Por isso exceções vêm antes de volume, e não há gráficos decorativos nem ranking de pessoas (ranking gera comparação ruim num time de 11 e não ajuda a agir).

1. **Faixa de atenção** (4 números clicáveis que abrem a lista): Atrasadas · Bloqueadas (com motivo ao passar o mouse) · Programadas de hoje não iniciadas · EMBs acima de 24h. Se tudo zero, aparece "Nada pedindo atenção".
2. **Hoje por pessoa**: uma linha por colaborador ativo: o que está fazendo agora (e há quanto tempo), quantas faltam hoje, quantas concluiu hoje. Mostra carga e quem está livre sem precisar perguntar.
3. **Próximos 7 dias**: programadas por dia, com quantidade e tipo. Antecipa picos de trabalho.
4. **EMB-23**: aguardando retorno por faixa de tempo (até 24h, 24 a 72h, mais de 72h) e por responsável pela cobrança. Hoje mais da metade passa de 24h; esse bloco é o que mais deve mudar com o app.
5. **Semana em números** (tabela pequena): concluídas, % no prazo, tempo médio de execução por tipo. Serve para conversa de melhoria, não para cobrança diária.
6. **Saúde dos avisos** (linha discreta, só se houver problema): e-mails com erro na fila.

Cada número do painel é calculado em `logica/painel.js` a partir das listas, para ter teste.

### 6.9 Cadastros (gestor)
Abas: Pessoas (convidar, papel, ativo, recebe e-mail), Tipos, Clientes (renomear, juntar duplicados, arquivar), Grupos de e-mail, Recorrências, Configurações (horários).

### 6.10 Perfil
Nome, ligar ou desligar e-mails, trocar senha.

### 6.11 EMB-23
- **Lista**: busca por número, ID legado, cliente ou motivo; filtros por status e "atrasados". Coluna com contagem regressiva das 24h (verde, amarelo nas últimas 4h, vermelho atrasado).
- **Novo EMB**: cabeçalho com os campos do formulário rev. 07 + Responsável pela cobrança (busca com criar, guardando nome e e-mail). Itens em grade editável. Botão **Colar do WMS**: a pessoa cola o relatório inteiro; o app reconhece as colunas pelo cabeçalho, formata posições (`F050071B` → `F05-007-1B`) e mostra prévia antes de aceitar. Ao salvar, mostra se virou Adequação.
- **Dividir em vários EMBs**: a partir de uma colagem com coluna de agrupamento, gera um EMB por grupo (equivalente à macro `embAdq`).
- **Imprimir**: página no layout do FM EMB 23 rev. 07, com o número grande, código de barras Code 128 e QR do número, e data/hora. CSS de impressão em A4.
- **Baixa (bipar)**: tela com um campo sempre focado. O leitor de código de barras funciona como teclado: bipa, o app abre o EMB, a pessoa arrasta ou escolhe o PDF escaneado e confirma. Grava `retornado_em`, `recebido_por` e o PDF. Também é possível digitar o número.
- **Detalhe**: dados, itens, PDF (visualizar), histórico, Gerar e-mail (assunto "EMB-23 ID-> E-00123 (CLIENTE) dd/mm/aaaa", cópia para o e-mail configurado).

---

## 7. Notificações e agendamentos

### 7.1 Rotinas no pg_cron (horário de Brasília)

| Rotina | Quando | O que faz |
|---|---|---|
| `gerar_recorrencias()` | todo dia 00h05 | Cria as ocorrências que entram na janela de antecedência. |
| `gerar_lembretes()` | todo dia 07h30 **[S]** | Para cada programada aberta, se hoje é D-X..D-1: aviso no app; e **um e-mail por pessoa** listando todos os seus lembretes do dia. |
| `avisar_hora_de_iniciar()` | a cada 15 min | Programada com prazo hoje e ainda `a_fazer`: aviso no app "Hora de iniciar? **Iniciei**" (uma vez por tarefa). |
| `avisar_emb_atrasado()` | a cada 15 min | EMB que acabou de passar de 24h: e-mail ao responsável pela cobrança, com cópia para quem criou **[S]**, e aviso no app para quem criou (uma vez). |
| `gerar_relatorio('manha')` | 08h30 | E-mail aos gestores (ver 7.3). |
| `gerar_relatorio('tarde')` | 17h30 | E-mail aos gestores. |
| `limpar_avisos()` | domingo | Apaga avisos lidos ou enviados com mais de 90 dias. |

Todas só inserem em `avisos` usando `chave` única, então rodar duas vezes não duplica nada. As rotinas são funções SQL testáveis chamando com uma data fixa.

Regra dos lembretes: com "me lembre X dias antes", avisa em cada dia de D-X até D-1 e no dia. X mínimo 2, então sempre há D-2, D-1 e D0. Exceção **[S]**: ocorrências de recorrência **diária** só avisam no dia, para não virar ruído (dúvida 3).

Quando o gestor cria e direciona uma tarefa, cada responsável recebe na hora um aviso no app "Nova tarefa para você" (sem e-mail, para não encher a caixa) **[S]**.

### 7.2 Envio de e-mail

**Plano A: Power Automate** (decisão do usuário: testar primeiro).

Fluxo "InvFlow · Carteiro":
1. Gatilho: Recorrência a cada 5 minutos.
2. HTTP POST para `.../fila-email/pegar` com o cabeçalho secreto.
3. Analisar JSON.
4. Para cada aviso: **Enviar e-mail (V2)** do Outlook (ou "de caixa compartilhada" se houver uma), com assunto, corpo HTML, para e cc.
5. HTTP POST para `.../fila-email/confirmar` com `ok: true`; num ramo "executar após falha", com `ok: false` e a mensagem.

O remetente é a **conta Andreani do usuário**, dona do fluxo (decisão de 25/11). Cuidado: se a senha da conta mudar ou a conexão do Outlook expirar no Power Automate, o fluxo para; os e-mails ficam na fila e o painel mostra o erro, então nada se perde. O passo a passo com prints vai em `docs/power-automate.md`.

Atenção: a ação **HTTP** é um conector premium e pode estar bloqueada por política de dados (DLP) da TI, mesmo com licença paga. É o primeiro teste a fazer (etapa 9).

**Plano B: carteiro em PowerShell** (só se o A falhar).
`carteiro.ps1` roda pelo Agendador de Tarefas do Windows a cada 5 minutos num PC da empresa que fica ligado, chama os mesmos dois endpoints e envia pelo Outlook instalado (COM). Se o PC estiver desligado, os e-mails esperam na fila e saem quando ele voltar; nada se perde.

### 7.3 Relatórios da gestão

- **08h30, plano do dia**: atrasadas, bloqueadas (com motivo), programadas de hoje por pessoa, EMBs acima de 24h, e-mails com erro. Link para o painel.
- **17h30, fechamento**: concluídas hoje (com duração), o que ficou aberto de hoje, bloqueadas, EMBs retornados hoje e ainda pendentes.

Sem anexos; HTML simples com tabelas, legível no celular. Se não houver nada em uma seção, ela não aparece.

---

## 8. Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Conector HTTP bloqueado no Power Automate | Testar na etapa 9 antes de qualquer outra coisa de e-mail; plano B pronto com os mesmos endpoints. |
| E-mail demais vira spam | Agrupar por pessoa; atribuição só no app; opção "recebe e-mail" no perfil. |
| Pessoas não apertam Iniciei/Concluí | Botões grandes, aviso "Hora de iniciar?", e o painel mostra não iniciadas. Piloto de 1 semana antes de valer. |
| Layout do formulário SGQ diferente do original | Usar o PDF/print do formulário em branco como referência e validar impressão com a qualidade. |
| Colunas do relatório do WMS mudarem | Reconhecer por nome de cabeçalho, não por posição; prévia antes de aceitar. |
| Projeto Supabase pausado | Consultas do carteiro mantêm ativo; documentar como reativar. |

---

## 9. Etapas de construção

Cada etapa é pequena, termina com algo testável e lista os arquivos que mexe. Uma sessão nova deve: ler este plano e `docs/decisoes.md`, fazer **só** a etapa pedida, rodar `node --test` e os testes SQL, atualizar `docs/decisoes.md` se decidir algo, e abrir um PR.

Ordem recomendada: 0 → 8 dá o app de tarefas usável; 9 → 12 traz e-mail, painel e relatórios; 13 → 18 é o EMB-23. As etapas do EMB dependem só de 1 a 3 e podem andar em paralelo com 9 a 12.

### Etapa 0. Preparação (com o usuário)
- Usuário cria o repositório no GitHub e o projeto no Supabase seguindo `docs/implantacao.md` (escrito nesta etapa). Ninguém pede senha no chat; a URL e a chave pública vão em `src/config.js`.
- **Pronto quando**: repositório existe, projeto Supabase existe, `config.js` aponta para ele.

### Etapa 1. Esqueleto e publicação
- `index.html`, `main.js`, `roteador.js`, `estilos/base.css`, workflow do Pages, `README.md`.
- **Pronto quando**: o site abre no endereço do GitHub Pages com uma tela "InvFlow" e navegação por hash entre telas vazias; `node --test` roda (mesmo sem testes ainda).

### Etapa 2. Login, pessoas e regras base
- Migração `001_pessoas.sql` (tabela, `eh_gestor()`, RLS, trigger que cria `pessoas` ao criar usuário), `configuracoes`, `dados/sessao.js`, `dados/pessoas.js`, `telas/login.js`, `telas/perfil.js`.
- **Pronto quando**: gestor e colaborador de teste entram e saem; colaborador não consegue mudar o próprio papel (teste em `supabase/tests/rls.sql`); pessoa inativa não lê nada.

### Etapa 3. Catálogos e "busca com criar"
- `002_catalogos.sql` com semente dos 7 tipos, `dados/catalogos.js`, `componentes/busca-com-criar.js`, aba Tipos/Clientes em `telas/cadastros.js`.
- **Pronto quando**: digitar "abbot" encontra "ABBOTT"; digitar nome novo mostra Criar "nome" e cria; criar "Abbott" de novo não duplica; colaborador não consegue renomear.

### Etapa 4. Tarefas: criar e mudar status
- `003_tarefas.sql` (tarefas, responsáveis, eventos, trigger de histórico e de transições, RLS), `logica/status.js` + testes, `logica/datas.js` + testes, `dados/tarefas.js`, `telas/nova-tarefa.js`, `telas/minhas.js`, `componentes/cartao-tarefa.js`.
- **Pronto quando**: criar demanda em 3 campos; Iniciei grava hora e Concluí grava hora; bloquear exige motivo; transição proibida é recusada pelo banco; atrasada aparece com selo; histórico registra cada passo.

### Etapa 5. Equipe e detalhe
- `telas/equipe.js`, `telas/tarefa-detalhe.js`, filtros. (Feito em 26/11; entrou também "juntar duplicados" com `004_juntar_duplicados.sql`, por isso as migrações seguintes subiram um número.)
- **Pronto quando**: gestor vê todas as tarefas agrupadas por pessoa, filtra por atrasadas, abre o detalhe com a linha do tempo e a duração; gestor cria tarefa para outra pessoa.

### Etapa 6. Tempo real e sino
- `005_avisos.sql` (tabela da seção 5.5 + RLS: cada um lê os seus), `dados/tempo-real.js`, `dados/avisos.js`, `componentes/sino.js`, `aviso-toast.js`; aviso "Nova tarefa para você" ao direcionar.
- **Pronto quando**: com duas janelas abertas, a mudança de status numa aparece na outra sem recarregar; tarefa direcionada gera aviso no sino do responsável.

### Etapa 7. Lembretes e "Hora de iniciar"
- `logica/lembretes.js` + testes, `006_rotinas_lembretes.sql` (funções `gerar_lembretes`, `avisar_hora_de_iniciar`, agendamento pg_cron), campo "me lembre X dias antes" na tela.
- **Pronto quando**: chamando as funções com data fixa, tarefa com X = 3 gera avisos em D-3, D-2, D-1 e D0, uma vez cada; X = 1 é recusado; e-mails do dia saem agrupados por pessoa (ainda só na fila).

### Etapa 8. Recorrências
- `logica/recorrencia.js` + testes, `007_recorrencias.sql` (tabela, `gerar_recorrencias`, pg_cron), opção "Repetir" na nova tarefa, aba Recorrências.
- **Pronto quando**: regra semanal seg/qua gera as tarefas certas, sem duplicar se a rotina rodar duas vezes; desativar a regra para de gerar; diária só avisa no dia.

### Etapa 9. E-mail pelo Power Automate (plano A)
- `supabase/functions/fila-email/index.ts` (pegar e confirmar, com trava), `docs/power-automate.md`, aviso tipo `teste` disparável pelo gestor em Configurações.
- **Pronto quando**: o usuário monta o fluxo seguindo o guia, clica "Enviar e-mail de teste" e o e-mail chega com remetente Andreani; aviso fica `enviado`; com o fluxo desligado e religado, nada é perdido nem duplicado.
- Se o conector HTTP estiver bloqueado: registrar em `docs/decisoes.md` e fazer a **Etapa 9B**.

### Etapa 9B. Carteiro PowerShell (só se o 9 falhar)
- `carteiro/carteiro.ps1`, `carteiro/LEIAME.md` (instalação no Agendador de Tarefas).
- **Pronto quando**: mesmo teste da etapa 9, enviando pelo Outlook do PC.

### Etapa 10. Painel do gestor
- `logica/painel.js` + testes, `telas/painel.js`.
- **Pronto quando**: os 6 blocos da seção 6.8 aparecem com dados de teste, cada número abre a lista certa, e colaborador não acessa a rota.

### Etapa 11. Relatórios 08h30 e 17h30
- `008_relatorios.sql` (`gerar_relatorio`, pg_cron), modelo HTML do e-mail.
- **Pronto quando**: chamando com data fixa, o relatório da manhã e o da tarde vão para a fila só para gestores, com as seções da 7.3 e sem seções vazias; chega no e-mail pelo carteiro.

### Etapa 12. Gerar e-mail e grupos
- `logica/email.js` + testes, aba Grupos de e-mail, botão no cartão e no detalhe.
- **Pronto quando**: o botão abre o Outlook com assunto e corpo certos, acentos corretos, e destinatários do grupo escolhido.

### Etapa 13. EMB-23: dados, criação e colagem do WMS
- `009_emb23.sql` (tabelas, sequence, trigger de adequação, RLS, bucket privado), `logica/emb/posicao.js`, `importar-wms.js`, `adequacao.js` + testes com exemplos reais, `dados/emb.js`, `telas/emb-lista.js`, `telas/emb-form.js`.
- Insumo: um exemplo do texto colado do WMS e 3 arquivos de `Arquivos\` (dúvida 5).
- **Pronto quando**: criar EMB gera E-00001, E-00002 sem colisão; colar o exemplo real gera os itens corretos com posições formatadas; posição com "SAL" vira Adequação.

### Etapa 14. EMB-23: impressão
- `telas/emb-imprimir.js`, `estilos/imprimir-emb.css`, código de barras e QR.
- Insumo: PDF do formulário rev. 07 impresso (dúvida 5).
- **Pronto quando**: a impressão em A4 bate visualmente com o formulário original lado a lado e o código de barras é lido pelo leitor do armazém.

### Etapa 15. EMB-23: baixa por bipagem
- `telas/emb-baixa.js`, upload para Storage, visualização do PDF no detalhe.
- **Pronto quando**: bipar o papel impresso abre o EMB certo; anexar o PDF e confirmar grava data, hora e quem recebeu; bipar um EMB já retornado avisa em vez de sobrescrever.

### Etapa 16. EMB-23: alerta de 24h e painel
- `avisar_emb_atrasado()` em `010_emb_alertas.sql`, cadastro de contatos de cobrança, bloco EMB no painel e nos relatórios, contagem regressiva na lista, Gerar e-mail do EMB (assunto padrão, cópia configurada, .eml com anexo).
- **Pronto quando**: EMB com 24h sem retorno gera um e-mail (uma vez) ao contato de cobrança, com cópia ao criador, e aparece no painel e no relatório das 08h30; Adequação nunca gera alerta.

### Etapa 17. EMB-23: dividir lista em vários EMBs
- `logica/emb/dividir.js` + testes, ação na tela de novo EMB.
- **Pronto quando**: uma colagem com 3 grupos gera 3 EMBs com os itens certos e números sequenciais.

### Etapa 18. EMB-23: migração do histórico (opcional)
- Script de importação dos `.xlsx` de `Arquivos\` (e, se desejado, `Arquivos antigos\`) com `id_legado`, status deduzido como hoje e PDFs casados pelo nome.
- **Pronto quando**: os 640 EMBs atuais aparecem na lista, buscáveis pelo ID antigo, e os PDFs órfãos ficam numa lista de conferência.

### Etapa 19. Piloto
- Cadastrar o time, uma semana de uso real, ajustes de texto e de avisos, desligar o app antigo.
- **Pronto quando**: o gestor confirma que acompanha o dia só pelo painel e pelos relatórios.

---

## 10. Dúvidas para o usuário

1. **Power Automate**: a sua licença inclui o conector **HTTP** (premium) e a TI permite usá-lo? (Remetente já decidido: a sua conta.) Se não souber, descobrimos no teste da etapa 9.
2. ~~Aparelhos~~ Respondida: só PC, com adaptação ao celular.
3. **Lembrete de tarefa diária recorrente**: tudo bem avisar **só no dia** (em vez de D-2 e D-1 todo dia)?
4. **EMB-23, responsável pela cobrança**: já decidido que só recebe e-mail, sem login. Falta só: o alerta de 24h vai **também com cópia para quem criou** o EMB? (O plano assume que sim.)
5. **Insumos do EMB-23**: posso ler no seu computador o `FM-EMB23.xlsm` (para copiar o layout de impressão) e alguns arquivos de `Arquivos\` (para exemplos da colagem do WMS)? Ou prefere mandar um PDF do formulário e um exemplo colado?
6. **Gestores**: quem são (nomes) e quantos? Todos recebem os relatórios das 08h30 e 17h30?
7. **Histórico do EMB**: quer migrar os 640 EMBs atuais (e os 940 antigos) ou começar do zero no app novo?
8. **Leitor de código de barras**: o armazém já tem leitor USB/coletor que lê Code 128 e QR?

---

## 11. Suposições reunidas

- Todos os ativos veem todas as tarefas e EMBs.
- Colaborador que cria tarefa precisa estar entre os responsáveis.
- Demanda nasce com prazo hoje 17h30.
- Lembretes diários saem às 07h30, antes do relatório das 08h30.
- Atribuição gera aviso só no app, sem e-mail.
- Recorrência diária só avisa no dia.
- Alerta de 24h do EMB vai com cópia para quem criou.
- Prazo do EMB é 24h corridas a partir da criação (não horas úteis).
- Login por e-mail Andreani e senha.
- Brasília = UTC-3 fixo.
- PDFs do EMB com ~300 KB cada.
- `.eml` com `X-Unsent: 1` abre como rascunho no Outlook clássico.
