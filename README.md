# InvFlow

App web do time de inventário para registrar, acompanhar e ser lembrado das atividades, com visibilidade para a gestão e um módulo para o EMB-23.

Site estático (HTML, CSS e JavaScript em módulos ES, **sem etapa de build**) publicado no GitHub Pages, com dados no Supabase.

- Site: https://invflow.github.io/taskManager/ (o endereço diferencia maiúsculas: `taskManager` com M maiúsculo; minúsculo dá 404)
- Supabase: projeto `dkpuzrxyajpniuqgfbhu` (https://dkpuzrxyajpniuqgfbhu.supabase.co)

---

## Para quem vai continuar o projeto (comece aqui)

O projeto está no meio da construção: **etapas 0 a 5 prontas** de um plano que vai da 0 à 19. A próxima é a **etapa 6 (tempo real e sino)**.

Leia nesta ordem:

1. Este README (visão geral, estado atual, pendências, como trabalhar).
2. [`docs/plano-invflow.md`](docs/plano-invflow.md): o plano completo (arquitetura, modelo de dados, telas, notificações, as etapas com "pronto quando", e as dúvidas ainda abertas na seção 10).
3. [`docs/decisoes.md`](docs/decisoes.md): o que foi decidido em cada etapa já feita. Onde ele diverge do plano, vale o `decisoes.md`.
4. [`docs/implantacao.md`](docs/implantacao.md): passos feitos à mão no Supabase (por etapa).
5. [`docs/levantamento-emb23.md`](docs/levantamento-emb23.md): como o EMB-23 funciona hoje em Excel (base das etapas 13 a 18).

A seção [Passar o projeto para outra conta](#passar-o-projeto-para-outra-conta) lista os acessos que precisam ser pedidos.

---

## Objetivo

App para gerenciar e visualizar as atividades do **time de inventário**: um armazém, cerca de 11 pessoas, uso no PC (com o layout se adaptando ao celular).

Prioridades, nesta ordem de desempate: **fácil e pouco burocrático** (criar uma demanda em até 3 campos e 10 segundos; iniciar e concluir é um toque), **notificação só quando ajuda** (todo aviso pede uma ação; e-mails agrupados por pessoa), **visibilidade para o gestor** (atrasado, bloqueado e não iniciado aparecem primeiro).

**Refeito do zero.** Existia um app anterior (feito com o ChatGPT: `server.py` com SQLite rodando num PC, `app.html`/`app.js`) que foi descartado por ser ruim. Nada dele é reaproveitado.

## Requisitos

- **Tarefas sem SKU e sem quantidade.** Local é opcional. Sem integração direta com o WMS.
- **Quem cria:** o colaborador cria tarefa para si, ou o gestor cria e direciona para alguém. Uma tarefa pode ter **vários responsáveis**.
- **Status:** A fazer, Em andamento ("Iniciei"), Bloqueada (com motivo), Concluída ("Concluí"), Cancelada. Histórico de cada passo e duração.
- **Tipos iniciais:** Inventários diários, Inventários programados, Auditorias, EMB-23, Inventários geográficos, Posições vazias, Validação das sobras. **Tipo e Cliente** são escolhidos digitando, com **criação na hora** se não existir.
- **Duas origens:**
  - **Programada:** tem dia marcado, pode ser **recorrente** (a regra gera uma tarefa nova a cada ocorrência) e pede o "Iniciei" na hora.
  - **Demanda:** surge no dia; prazo padrão hoje 17h30.
- **Lembretes:** "me lembre X dias antes", com **mínimo de 2 dias**, então sempre há D-2, D-1 e o dia.
- **Relatórios por e-mail só para a gestão**, às **08h30** (plano do dia) e **17h30** (fechamento).
- **Papéis:** gestor e colaborador. Todos veem todas as tarefas; Painel e Cadastros só para gestor.
- **EMB-23** (formulário de transferência de mercadoria do SGQ, hoje em Excel):
  - **ID curto sequencial** (ex. `E-00123`) e **código de barras/QR** impresso; a baixa é feita bipando o papel e anexando o PDF.
  - Campo **"Responsável pela cobrança"**: essa pessoa **só recebe e-mail, não tem login** (vem de um cadastro de contatos de cobrança).
  - **Alerta de 24h** sem retorno: e-mail ao responsável pela cobrança **com cópia para quem criou** o EMB.
  - Colar o relatório do WMS para gerar os itens; posição com "SAL" vira Adequação (sem cobrança); dividir uma lista em vários EMBs.

---

## Arquitetura

| Peça | Escolha |
|---|---|
| Interface | Site estático no **GitHub Pages**, sem build. `supabase-js` 2.58.0 via CDN jsDelivr com versão fixa. |
| Banco, login, tempo real, arquivos | **Supabase** (Postgres com regras RLS, Auth, Realtime, Storage). Plano gratuito. |
| Agendamentos | **pg_cron** no Supabase (lembretes, recorrências, relatórios, alerta do EMB). |
| E-mail | Uma fila `avisos` no banco, lida por um "carteiro". **Plano A: Power Automate** na conta da empresa do usuário (licença paga), que envia pelo Outlook. **Plano B:** script PowerShell num PC da empresa enviando pelo Outlook instalado (Agendador de Tarefas a cada 5 min). |
| Testes | `node --test` para `src/logica/`; scripts SQL para as regras do banco. |

Fuso fixo de Brasília (UTC-3). Detalhes completos nas seções 2, 5 e 7 do plano.

---

## Progresso

| Etapa | O que entrega | Situação |
|---|---|---|
| 0 | Repositório, projeto Supabase, `src/config.js` | feita (25/11/2026) |
| 1 | Esqueleto, roteador por hash, publicação no Pages | feita, PR #1 |
| 2 | Login, pessoas, papéis e regras de acesso (`001_pessoas.sql`), Perfil, Cadastros > Pessoas | feita, PR #2 |
| 3 | Tipos e clientes com "busca com criar" (`002_catalogos.sql`) | feita, PR #3 |
| 4 | Tarefas: criar, Iniciei, Concluí, bloquear, editar, cancelar; Minhas tarefas (`003_tarefas.sql`) | feita, PR #4 |
| 5 | Equipe (filtros no endereço), detalhe com linha do tempo e duração, juntar duplicados (`004_juntar_duplicados.sql`) | feita, PR #5 (26/11/2026) |
| **6** | **Tempo real e sino de avisos** (`005_avisos.sql`) | **próxima** |
| 7 | Lembretes e "Hora de iniciar" (`006_rotinas_lembretes.sql`) | a fazer |
| 8 | Recorrências (`007_recorrencias.sql`) | a fazer |
| 9 | E-mail pelo Power Automate (Edge Function `fila-email`) | a fazer |
| 9B | Carteiro PowerShell, só se o 9 falhar | se preciso |
| 10 | Painel do gestor | a fazer |
| 11 | Relatórios 08h30 e 17h30 (`008_relatorios.sql`) | a fazer |
| 12 | Gerar e-mail e grupos de e-mail | a fazer |
| 13 | EMB-23: dados, criação e colagem do WMS (`009_emb23.sql`) | a fazer |
| 14 | EMB-23: impressão no layout do formulário | a fazer |
| 15 | EMB-23: baixa por bipagem | a fazer |
| 16 | EMB-23: alerta de 24h e painel (`010_emb_alertas.sql`) | a fazer |
| 17 | EMB-23: dividir lista em vários EMBs | a fazer |
| 18 | EMB-23: migração do histórico (opcional) | a fazer |
| 19 | Piloto de uma semana com o time | a fazer |

Ordem recomendada: 6 a 8 completam o app de tarefas; 9 a 12 trazem e-mail, painel e relatórios; 13 a 18 é o EMB-23, que depende só das etapas 1 a 3 e pode andar em paralelo.

**Atenção à numeração das migrações:** a etapa 5 incluiu `004_juntar_duplicados.sql`, então todas as migrações seguintes estão um número acima do que o plano dizia originalmente (o plano já foi corrigido).

### Telas

| Endereço | Tela | Situação |
|---|---|---|
| `#/minhas` | Minhas tarefas (inicial) | pronta: Agora, Hoje, Próximos dias, Mais adiante; **+ Nova** cria tarefa |
| `#/equipe` | Equipe | pronta: por pessoa ou por prazo, filtros no endereço (`#/equipe?atrasadas=1&pessoa=...`) |
| `#/tarefa/<id>` | Detalhe da tarefa | pronto: dados, status, duração, linha do tempo |
| `#/painel` | Painel do gestor (só gestor) | chega na etapa 10 |
| `#/emb` | EMB-23 | chega na etapa 13 |
| `#/cadastros` | Cadastros (só gestor) | Pessoas, Tipos e Clientes (com Juntar...) prontos |
| `#/perfil` | Perfil | pronto: nome, e-mails, senha, sair |

---

## Pendências em aberto

### 1. Migrações coladas no Supabase

O site não aplica migrações sozinho: cada arquivo de `supabase/migrations/` é colado à mão no **SQL Editor** do Supabase e executado (**Run**), na ordem, depois do merge da etapa. Todas podem rodar de novo sem estragar nada. Passo a passo em `docs/implantacao.md`.

- [ ] `001_pessoas.sql` (etapa 2)
- [ ] `002_catalogos.sql` (etapa 3)
- [ ] `003_tarefas.sql` (etapa 4)
- [ ] `004_juntar_duplicados.sql` (etapa 5)

Não dá para saber pelo repositório quais já foram aplicadas. Para conferir, rode no SQL Editor:

```sql
select
  to_regclass('public.pessoas')         is not null as "001_pessoas",
  to_regclass('public.tipos_atividade') is not null as "002_catalogos",
  to_regclass('public.tarefas')         is not null as "003_tarefas",
  exists (select 1 from pg_proc where proname = 'juntar_no_catalogo') as "004_juntar_duplicados";
```

Onde aparecer `false`, cole e rode a migração correspondente.

### 2. Publicação do GitHub Pages (PR #6)

Em 26/11 o site "não atualizava": dois deploys falharam por erro passageiro do GitHub e o navegador guardava arquivos velhos. O **PR #6** ("Site sempre atualizado depois de publicar") põe versão nos arquivos publicados e tenta o deploy de novo se falhar. **Em 30/11/2026 ele ainda estava aberto, sem merge.** Revise e faça o merge antes de seguir. Se o site parecer desatualizado, veja primeiro se a última execução do workflow na `main` passou no job de publicação (aba Actions).

Depois do PR #6, todo import novo precisa ser relativo (`'./x.js'`) para receber a versão.

### 3. Dúvidas ainda sem resposta (seção 10 do plano)

1. O Power Automate da conta da empresa tem o conector **HTTP** (premium) liberado pela TI? Descobre-se no teste da etapa 9; se não tiver, vai o plano B.
2. Tarefa diária recorrente avisa **só no dia** (em vez de D-2 e D-1 todo dia)? O plano assume que sim.
3. Insumos do EMB-23: o formulário em branco (layout de impressão) e exemplos do texto colado do WMS.
4. Quem são os gestores e se todos recebem os relatórios.
5. Migrar ou não o histórico de EMBs (cerca de 640 atuais e 940 antigos).
6. O armazém tem leitor de código de barras que lê Code 128 e QR?

---

## Como trabalhar

Este projeto foi construído com o Claude (Claude Code), assim:

- **Planejar com um modelo forte, construir com um mais rápido.** No estilo "opusplan" feito à mão: Opus para planejar ou decidir algo novo, Sonnet (esforço médio) para executar uma etapa já descrita no plano. Vale avisar quando trocar.
- **Uma etapa por vez, um PR por etapa.** A sessão lê o plano e o `docs/decisoes.md`, faz só a etapa pedida, roda `node --test` e os testes SQL, registra as decisões novas em `docs/decisoes.md`, acrescenta os passos manuais em `docs/implantacao.md` e abre o PR.
- **O usuário faz o que precisa de acesso:** revisa e faz merge do PR e cola a migração no SQL Editor do Supabase. Ninguém pede senha nem chave secreta no chat.
- **Regras do código:** telas nunca importam o Supabase direto (só `src/dados/`); `src/logica/` nunca importa `dados/` nem `interface/`; mudanças de tarefa passam pelas funções do banco (`criar_tarefa`, `mudar_status_tarefa`, `editar_tarefa`), não por gravação direta nas tabelas.

Para começar a etapa 6 numa sessão nova, algo como: *"Leia o README, `docs/plano-invflow.md` e `docs/decisoes.md` e faça só a etapa 6 do plano, com testes, atualizando `docs/decisoes.md` e `docs/implantacao.md`, e abra um PR."*

---

## Passar o projeto para outra conta

Nada do histórico de conversas com o Claude vai junto: todo o contexto necessário está neste repositório (`README.md` e `docs/`). Acessos que o novo responsável precisa pedir:

| Acesso | Com quem | Para quê |
|---|---|---|
| **GitHub:** colaborador do repositório `invFlow/taskManager` (Settings > Collaborators), ou o próprio repositório transferido | dono da conta `invFlow` | Criar branches, abrir e fazer merge de PRs. Configurar o Pages e segredos do Actions exige ser admin. |
| **Supabase:** membro da organização do projeto `dkpuzrxyajpniuqgfbhu` (Organization > Team > Invite) | dono do projeto Supabase | Colar migrações no SQL Editor, criar usuários, ver logs, configurar pg_cron e Edge Functions. |
| **Usuário no app** (gestor, se for testar como gestor) | um gestor atual, pelo painel do Supabase (Authentication > Users > Add user) | Entrar no site para testar. |
| **Claude Code:** conectar o GitHub e instalar o app do Claude no repositório | o próprio novo responsável (e o dono do repo, se pedir aprovação) | Deixar o Claude abrir PRs no repositório. |
| **Power Automate / Outlook** (etapa 9) | uma conta da empresa com licença | O e-mail sai da conta de quem é dono do fluxo. Hoje a ideia é a conta do usuário original; se mudar de dono, o remetente muda. |

Se o repositório for transferido para outra conta, o endereço do site muda (`https://<nova-conta>.github.io/taskManager/`). Nesse caso: ligar o Pages de novo (Settings > Pages > Source: GitHub Actions) e trocar o endereço em Supabase > Authentication > URL Configuration (Site URL e Redirect URLs).

A chave secreta do Supabase (`service_role`) e senhas **nunca** vão para o repositório nem para o chat. Peça acesso ao painel em vez de pedir a chave.

---

## Rodar no seu PC

Os módulos ES não abrem direto do arquivo (`file://`), então é preciso um servidor local simples. Na pasta do projeto:

```
python -m http.server 8000
```

e abra http://localhost:8000. Qualquer outro servidor estático serve. Para o login funcionar no PC, `http://localhost:8000/` precisa estar nas Redirect URLs do Supabase.

## Testes

Precisa do Node.js 20 ou mais novo. Na pasta do projeto:

```
node --test
```

Os testes ficam em `tests/` e cobrem só código puro (sem tela e sem banco).

As regras do banco têm testes em `supabase/tests/rls.sql` (pessoas), `supabase/tests/catalogos.sql` (tipos e clientes), `supabase/tests/tarefas.sql` (tarefas) e `supabase/tests/juntar.sql` (juntar duplicados). Para rodar num Postgres local vazio:

```
DATABASE_URL=postgres://usuario:senha@localhost:5432/banco_de_teste supabase/tests/rodar-local.sh
```

Ou cole cada arquivo de teste no SQL Editor do Supabase (não deixam nada gravado).

## Publicação

O workflow `.github/workflows/pages.yml` roda os testes (JavaScript e SQL) em todo pull request e, a cada push na `main`, publica `index.html` e `src/` no GitHub Pages.

Configuração única, feita por quem administra o repositório: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Organização do código

```
index.html          casca única, carrega src/main.js
src/main.js         inicia o app e o roteador
src/config.js       URL do Supabase e chave pública (anon)
src/roteador.js     rotas por hash (#/minhas, #/equipe ...)
src/logica/         código puro, sem tela e sem banco, com testes
src/dados/          único lugar que fala com o Supabase
src/interface/      telas e componentes
src/estilos/        CSS
supabase/           migrações SQL e testes das regras de acesso
tests/              node --test
docs/               plano, decisões, implantação e levantamento do EMB-23
```

## Segurança

`src/config.js` guarda só a chave **pública** (anon) do Supabase, que pode ficar no site porque todo acesso passa pelas regras RLS do banco. A chave secreta (`service_role`) **nunca** entra no repositório. O cadastro aberto do Supabase fica desligado: pessoas são criadas pelo gestor no painel.
