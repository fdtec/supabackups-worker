# supabackups-worker

Modelo do repositório que roda os backups do [Supabackups](https://supabackups.com.br), da FDTEC,
no GitHub Actions da sua conta.

## Como usar

1. Clique em **Use this template** > **Create a new repository**, com o nome `supabackups-worker`
   e a visibilidade **Private**. O painel abre esta tela já preenchida (Configurações > GitHub).
2. Volte ao painel e instale o app **Supabackups** escolhendo "Only select repositories" e só este
   repositório.
3. No painel, cadastre a chave de criptografia, grave o token do worker e a connection string de
   cada projeto. O painel grava tudo como secrets daqui; você não precisa editar nada.

## O que tem aqui

Só o workflow [`.github/workflows/backup.yml`](.github/workflows/backup.yml): ele roda quando o
painel pede (a rotina do dia às 06:00 UTC, 03h de Brasília, "Fazer backup agora" e "Testar
conexão"), com uma reserva agendada às 08:30 UTC que não repete o que já rodou, e chama a
action central [`fdtec/supabackups-action`](https://github.com/fdtec/supabackups-action), que faz
o dump, criptografa com a sua chave e envia o arquivo.

## Secrets

Gravados pelo painel, já criptografados no seu navegador:

| Secret | O que é |
| --- | --- |
| `SUPABACKUPS_WORKER_TOKEN` | Token da sua organização, para o workflow falar com o painel |
| `SUPABACKUPS_DB_<REF>` | Connection string de leitura de cada projeto (Session Pooler) |

A FDTEC não vê esses valores, e o painel recebe só os arquivos já criptografados: só a sua chave
privada `age` abre os backups.

## Minutos do GitHub Actions

Os backups usam os minutos da sua conta. Um projeto pequeno leva cerca de 1 a 2 minutos por dia.
Para mudar o horário, troque o `cron` do workflow.
