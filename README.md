# Indicaê · Posts automáticos no Instagram

A cada 2 dias, às 8h, o robô:
1. busca uma notícia de Sobral no Google Notícias (pula crime, acidente e política);
2. monta a legenda e as artes do **feed** (4:5) e do **stories** (9:16);
3. abre uma **Issue de prévia** aqui no GitHub (você recebe aviso por e-mail e no app);
4. depois de **4 horas**, se você não cancelou, publica feed + stories no @indicaesobral.

Tudo roda na nuvem do GitHub, de graça. O computador pode ficar desligado.

## Como cancelar ou mudar um post
- **Cancelar:** feche a Issue ou coloque a etiqueta `cancelar`.
- **Mudar a legenda:** edite a descrição da Issue (só o texto dentro do bloco da legenda).
- **Publicar antes:** Actions → "2 - Publicar aprovados" → Run workflow (só publica depois das 4h).

## Configuração (uma vez só)

### 1. Instagram
1. No app do Instagram: Configurações → Tipo de conta → mude para **Conta comercial** (ou Criador).
2. Entre em developers.facebook.com → **Meus apps** → **Criar app** → tipo "Empresa".
3. No app, adicione o produto **Instagram** → "API do Instagram com login do Instagram".
4. Em "Gerar tokens de acesso", clique em **Adicionar conta** e entre com o @indicaesobral.
5. Copie o **token** e o **ID da conta do Instagram** que aparecem ali.
   (Permissões necessárias: `instagram_business_basic` e `instagram_business_content_publish`.)

### 2. GitHub
Em Settings → Secrets and variables → Actions → **New repository secret**, crie:
| Nome | Valor |
|---|---|
| `IG_TOKEN` | o token do passo 1.5 |
| `IG_USER_ID` | o ID da conta do passo 1.5 |
| `GH_PAT` | (opcional) token do GitHub com permissão "Secrets: write" neste repositório, para o robô renovar o token do Instagram sozinho |

Em Settings → Actions → General → "Workflow permissions": marque **Read and write permissions**.

> O repositório precisa ser **público**: o Instagram baixa as imagens pelo link do GitHub. Não há senha nem token no código; eles ficam só nos Secrets.

### 3. Testar
Actions → "1 - Preparar post (prévia)" → **Run workflow**. Em 1 minuto aparece a Issue com a prévia.

## Ajustes fáceis (arquivo `config.json`)
- `horas_para_cancelar`: prazo da prévia (padrão 4).
- `buscas_noticias`: o que procurar no Google Notícias.
- `palavras_proibidas`: temas que nunca viram post.
- `chamadas`: frases de chamada para o Indicaê (sorteia uma por post).
- `hashtags`, `cores`.

Frequência: arquivo `.github/workflows/1-preparar-post.yml`, linha `cron` (`0 11 */2 * *` = a cada 2 dias, 8h de Brasília).

## Token do Instagram
Vale 60 dias. O robô tenta renovar nos dias 1 e 15. Sem o `GH_PAT`, gere um token novo a cada ~50 dias e atualize o segredo `IG_TOKEN`.
