# Running Plan 2026–2027

**App:** https://rafaeloertel.github.io/running/

App pessoal do plano anual de corrida (meta: baixar o tempo na meia maratona). Projeto de hobby.

- **App** (`index.html`): treino do dia com planejado x feito, calendário mensal, 51 semanas, evolução (carga, forma, volume, intensidade, força, recuperação, previsão de prova), registro manual com esforço percebido e notas, "Conta como…" para ligar uma atividade a outro treino, `.FIT` para o relógio e agenda `.ics`. Menu lateral no computador; atalhos H, C, S, E, T, A e setas. No celular, adicione à Tela de Início pelo Safari.
- **Login e dados** (Supabase): "Entrar com a Microsoft" e todos os registros num banco, iguais em qualquer aparelho; cada alteração guarda a versão anterior (tabela `history`).
- **Ponte Garmin, ida** (`tools/garmin_sync.py`): envia e agenda no Garmin Connect os treinos dos próximos 14 dias, todo domingo à noite; apaga do relógio os treinos futuros que saíram do plano.
- **Ponte Garmin, volta** (`tools/garmin_results.py`): de hora em hora (6h37 às 22h37) busca atividades, sono, VFC, FC de repouso, prontidão e previsões, grava no banco e liga cada atividade ao treino pelo código no nome (ex.: `S02-Qua`).
- **Hospedagem**: GitHub Pages, a partir da raiz da branch `main`.

> **Este repositório é público e só tem código.** Nenhum dado, exportação ou cópia de segurança entra aqui, e nenhum segredo. A cópia de segurança semanal do banco fica num repositório **privado** à parte. Os robôs escrevem no registro do GitHub (que também é público) só contagens e títulos do plano.

## Segurança
- Só o e-mail da tabela `allowed_emails` consegue criar conta; qualquer outra conta Microsoft é recusada no cadastro.
- Regras de acesso (RLS) em todas as tabelas: cada usuário só lê e grava o que é seu.
- No site vai só a chave **pública** (`sb_publishable_…`), protegida pelas regras. A chave **secreta** (`sb_secret_…`) fica apenas no segredo `SUPABASE_SECRET_KEY` do GitHub, usada pelos robôs.
- Segredos do GitHub (Settings › Secrets and variables › Actions): `SUPABASE_SECRET_KEY` e `GARMIN_TOKENS`. Nunca em arquivo, print ou conversa.

## Configuração (uma vez)
1. **Microsoft Entra ID, Registros de aplicativo**: app "Running Plan", só contas pessoais Microsoft, redirect **Web** `https://daeokijmcstzxiaryaks.supabase.co/auth/v1/callback`, segredo do cliente (a coluna **Valor**).
2. **Supabase, Authentication**: provedor Azure com o Client ID, o Valor do segredo e Tenant URL `https://login.microsoftonline.com/9188040d-6c67-4c5b-b112-36a304b66dad`; em URL Configuration, Site URL `https://rafaeloertel.github.io/running/` e Redirect URL `https://rafaeloertel.github.io/running/**`.
3. **GitHub**: Settings › Pages › Deploy from a branch › `main` / `(root)`; segredos `SUPABASE_SECRET_KEY` e `GARMIN_TOKENS`.
4. Entrar uma vez no site (cria o usuário) e rodar os robôs em **Actions**.

## Garmin
No computador (Windows: abra o `cmd` pela barra de endereço da pasta do projeto), com Python 3.10+:
```bash
pip install -r requirements.txt
python tools/garmin_login.py      # imprime o GARMIN_TOKENS (trate como senha)
```
Em **Actions**: "Enviar treinos ao Garmin" e "Buscar resultados do Garmin" têm botão **Run workflow**; depois rodam sozinhos. O token do Garmin vence de tempos em tempos: o app mostra um aviso no topo quando a busca falha ou para; aí é gerar o token de novo e trocar o segredo.

- **Alvo de FC nos treinos**: desligado (`HR_TARGETS`, padrão `"0"`) até as zonas serem recalibradas pelo teste de limiar. Para religar: `HR_TARGETS: "1"` no `garmin-sync.yml` e rodar o envio com reenvio forçado.
- **Casamento atividade × treino**: primeiro o vínculo explícito (código do treino no nome da atividade, ou "Conta como…" no app); depois o treino do mesmo dia; se o dia não tinha treino, o anterior ou o seguinte, com ao menos 60% da duração. Várias atividades no mesmo treino somam.
- **Status**: feito (75% ou mais da distância planejada; bike pela duração; força 50% da duração), parcial ou não feito.
- **Carga**: TRIMP de Banister (duração × intensidade pela FC; sem FC, pelo esforço percebido). Condicionamento = 42 dias, fadiga = 7 dias, forma = a diferença.

Limites: a ponte usa a biblioteca **não oficial** [python-garminconnect](https://github.com/cyberjunky/python-garminconnect). Sem internet, use **Baixar para o relógio** e copie o `.FIT` para `GARMIN/NewFiles`.

## Mudar o plano
```bash
python tools/build_plan.py      # gera plan.json
python tools/embed_plan.py      # copia o plano para dentro do index.html
```
Suba `plan.json` e `index.html` e rode "Enviar treinos ao Garmin": o robô troca no relógio o que mudou e apaga o que saiu.

## Prévia local
`python -m http.server` na pasta e abra `http://localhost:8000`. Sem login o app vai para a tela de entrar; `?hoje=2027-05-29` simula outra data.

## Arquivos
| Arquivo | Para quê |
| --- | --- |
| `index.html` | O app (com o plano embutido como reserva) |
| `login.html` | Tela de entrada com a Microsoft (via Supabase) |
| `plan.json` | As 51 semanas (de 23/11/2026), 302 sessões, a prova (Meia Internacional do Rio, 15/08/2027) e as zonas |
| `.nojekyll` | Impede o GitHub Pages de processar o JavaScript |
| `assets/supabase.js` | Biblioteca do Supabase, hospedada no próprio site |
| `assets/rp-*`, `assets/manifest.webmanifest` | Logo, ícones do app, favicon e manifesto |
| `tools/supa.py` | Acesso dos robôs ao banco (chave secreta) |
| `tools/garmin_login.py` | Login no Garmin, gera o `GARMIN_TOKENS` |
| `tools/garmin_sync.py` | Envia, agenda e apaga treinos no Garmin Connect |
| `tools/garmin_results.py` | Busca resultados e recuperação |
| `tools/build_plan.py`, `tools/embed_plan.py` | Geram o plano e o embutem no app |
| `.github/workflows/garmin-sync.yml` | Envio semanal ao Garmin + botão manual |
| `.github/workflows/garmin-results.yml` | Busca de resultados de hora em hora + botão manual |
| `.github/workflows/manter-ativo.yml` | Evita que o GitHub desligue as rotinas depois de 60 dias sem commit |

## Banco (Supabase `running-plan`)
`activities` (Garmin e manuais; exclusão só marca `deleted_at`; `session_id` liga ao treino, `nenhum` = atividade extra, `auto` = pela data), `wellness_days`, `race_predictions`, `notes` (esforço e notas), `progress` (marcações), `settings`, `sent_workouts`, `robot_runs`, `history` (versão anterior de cada alteração), `allowed_emails`.
