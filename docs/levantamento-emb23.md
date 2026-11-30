# EMB-23: como funciona hoje (levantamento de 25/11/2026)

Fontes: `FM-EMB23.xlsm` (gerador), `EMB.xlsm` (painel + alerta), pasta `EMB23` na rede da operação (OneDrive). Apenas leitura, nenhuma macro executada.

> Cópia para o repositório (público): nomes de pessoas, usuários e caminhos internos foram retirados.

## 1. Peças do processo

| Peça | Papel |
|---|---|
| `FM-EMB23.xlsm` | Formulário FM EMB 23 (rev. 07) "Transferência de mercadoria". Gera o ID, salva cópia em `Arquivos\`, imprime e monta e-mail. |
| `Arquivos\` | Um `.xlsx` por EMB, nome `<ID>-<usuário Windows>.xlsx`. 640 arquivos (11/03/2026 a 24/11/2026). |
| `Escaneados\` | PDF do documento assinado, nome `<ID>.pdf`, salvo à mão. 694 PDFs. |
| `Arquivos antigos\` | 940 EMBs de 12/2024 a 10/03/2026 (arquivados para aliviar o Power Query). |
| `Grupos\` | Grupos de e-mail em `.txt` (8 grupos: por pessoa, por liderança e 2 de teste). |
| `Codigo\` | Vazia. `validador.txt` (vazio) serve só para a macro reconhecer a pasta. |
| `EMB.xlsm` | Power Query lê as pastas e monta a aba PRINCIPAL com o status; macro envia o e-mail de pendentes. |

## 2. Estrutura do formulário (aba EMB23)

Cabeçalho: CLIENTE, MOTIVO, SOLICITANTE, DEPARTAMENTO, RESP. TRANSFERÊNCIA SISTÊMICA, RESP. TRANSFERÊNCIA FÍSICA, RESP. OPERACIONAL, DATA/HORÁRIO (`=NOW()`), ID (K5).

Itens (linha 12 em diante): ORIGEM (Posição, Status) | PRODUTO (SKU, Lote, Série, Quant., Remessa/NFD, Categoria) | DESTINO (Posição, Status) | OBS.

Outras abas: `Layout` (colagem de um relatório do WMS: OL, SKU, STATUS, LOTE, LIVRE, CATEGORIA, DE, PARA...), `Layout macro`, `config` (caminho da pasta e cliente extraído de A3).
Macro `transfereLayout` copia o Layout para o formulário e formata posição `F050071B` como `F05-007-1B`.
Macro `embAdq` divide uma planilha com vários IDs na coluna K em um arquivo por ID (usada para adequações em lote).

Exemplo real: cliente ABBOTT, motivo "AJUSTE DE SOBRAS - REVERSA", 40 linhas de 99C para 05B.

## 3. Como o ID é gerado

`dd` + `mm` + último dígito do ano + `hh` + minuto (sem zero à esquerda) + 1 dígito aleatório (0 a 9).
Ex.: `2411610527` = 24/11/(202)6, 10h52, aleatório 7.

Problemas encontrados:
- Comprimento variável: 552 IDs com 10 dígitos, 84 com 9 (minuto < 10) e 4 com 11.
- Pode colidir: só 10 valores possíveis por minuto, e a checagem de duplicidade compara os 10 primeiros caracteres do nome do arquivo, o que falha para IDs de 9 dígitos.
- Ano com um dígito repete a cada 10 anos.
- Longo e sem significado para digitar.

## 4. Como a baixa (escaneamento) é detectada

Não há baixa explícita. O Power Query cruza nomes de arquivo:
- `Arquivos\` dá ID, usuário (parte depois do "-") e quantidade de posições (linhas do formulário).
- `Escaneados\` dá ID e data de criação do PDF.
- Status: **ADEQUAÇÃO** se alguma posição de origem ou destino contém "SAL" (não exige retorno); **ESCANEADO** se existe PDF com o mesmo ID; senão **PENDENTE**.

Ponto fraco: depende de alguém digitar o nome do PDF exatamente igual ao ID. Dos 694 PDFs, 102 não casam com nenhum EMB atual: 43 com sufixo ou texto (`-2`, `(2)`, `170361247-1` a `-8`, uma data), 7 com zero à esquerda trocado e 52 sem correspondência (erro de digitação ou EMB já arquivado). Vários EMBs podem estar "PENDENTES" só por nome errado no PDF.

Os caminhos do Power Query estão fixos no perfil Windows de uma pessoa, então só funciona no computador dela.

## 5. Como o alerta é enviado

Macro `main` de `EMB.xlsm`, executada manualmente:
1. Atualiza a consulta.
2. Para cada usuário com EMB PENDENTE, envia e-mail pelo Outlook para `<usuário>@<domínio da empresa>`, com cópia fixa para três pessoas da equipe.
3. Assunto "EMBs pendentes de retorno - dd/mm/aaaa"; corpo "favor cobrar a operação" + lista de IDs; anexa os `.xlsx` pendentes. Assinatura fixa com o nome de uma pessoa.

O alerta vai para quem **criou** o EMB, não para a operação nem para um responsável. Não há prazo nem aging no e-mail, só a lista.

No gerador, o e-mail de envio do EMB (assunto "EMB-23 ID-> <ID> (<cliente>) dd/mm/aaaa", cópia para a caixa de e-mail do inventário) abre para revisão antes de enviar, com destinatário em branco ou de um grupo salvo.

## 6. Volume e histórico

- Total: cerca de 1.580 EMBs desde 12/2024 (940 antigos + 640 atuais).
- Ritmo atual: em média 70 por mês, com pico de 114 em maio/2026. Cerca de 3 a 4 por dia útil.
- Por criador (desde 03/2026): quatro pessoas fazem quase todos (296, 157, 137 e 50).
- Status hoje (640): 592 escaneados, 48 adequações, **6 pendentes** (1, 1, 2, 7, 7 e 14 dias).
- Tempo até o PDF aparecer (592 casos): mediana de 25h; 44% dentro de 24h, 29% de 1 a 3 dias, 17% de 3 a 7 dias, 7% acima de 7 dias. Ou seja, mais da metade estoura o prazo de 24h.
  (Medido pela data de modificação dos arquivos; aproximado. 24 casos com datas inconsistentes ficaram de fora.)

## 7. O que replicar no app

- Formulário com os mesmos campos de cabeçalho e itens (origem, produto, destino), já que é documento do SGQ (FM EMB 23 rev. 07). A impressão deve manter o layout.
- Importar itens colando o relatório do WMS (o que a aba Layout faz hoje), com a formatação de posição `F05-007-1B`.
- Status ADEQUAÇÃO automático quando há posição "SAL", sem cobrar retorno.
- Dividir uma lista em vários EMBs (equivalente ao `embAdq`).
- Grupos de e-mail para envio e botão "gerar e-mail" que abre no Outlook.

## 8. O que melhorar

1. **ID curto sequencial** (ex. `E-0123`) gerado pelo banco: sem colisão, comprimento fixo, fácil de ditar.
2. **Código de barras ou QR no documento impresso.** Na devolução, bipar o código para dar baixa e anexar o PDF ao registro certo. Isso elimina o casamento por nome de arquivo e os 102 PDFs órfãos.
3. **Baixa explícita** com data, hora e quem recebeu, em vez de deduzir pela data do arquivo.
4. **Prazo de 24h com contagem visível** e destaque de atrasados no painel do gestor; alerta automático (sem macro manual) às 08h30 e 17h30, para criador e responsável operacional.
5. **Responsável operacional como campo de escolha**, para o alerta chegar a quem precisa devolver.
6. **Indicadores**: abertos, atrasados, tempo médio de retorno por cliente, motivo e turno.
7. **Sem caminhos fixos por usuário** nem dependência do Excel de uma só pessoa.
8. **Migração**: importar os 640 atuais (e, se quiser, os 940 antigos) mantendo o ID antigo como "ID legado" para buscas.
