# FLPD Engine

**Versão atual: 1.21.0**

Hub de programas, macros e ferramentas para quem joga no PC (Windows 10/11). Um projeto só gera dois apps:

- **FLPD Engine** (Cliente): o app de quem usa. Ativa a key, usa os programas e se atualiza sozinho.
- **FLPD Admin**: o painel do dono. Edita o conteúdo, gera keys e cupons, vê clientes e pedidos.

Os dois conversam pelo **Supabase**. O que é editado no Admin chega no Cliente em até ~20 segundos, sem precisar mandar app novo.

---

## O que o app tem

### Início
- Boas-vindas com frases que mudam toda vez que o app abre e foto de perfil (aceita **GIF animado**).
- Jogos favoritos, o que está grátis no momento e a música que está tocando.
- Tour rápido para quem usa pela primeira vez.

### Programas e Arsenal
- Macros e ferramentas por categoria (Fortnite, Desempenho, utilidades).
- **Macro de Fortnite:** reconhece lobby, telas de modo e de descoberta, e conta os tesouros por print da tela. Não lê a memória do jogo nem mexe no anti-cheat.
- **Atualizador do PC (checkup):**
  - Drivers antigos, genéricos ou com problema (Wi-Fi, rede, vídeo, som, Bluetooth, chipset).
  - Atualizações do Windows Update e programas desatualizados (winget).
  - Caixinhas para escolher o que atualizar, mais os botões **Atualizar selecionados** e **Atualizar tudo**.
- Booster, limpador, mira (crosshair), conversor, downloader, monitor e outras ferramentas.
- Mini painel do farm, fixo por cima do jogo.

### Sala (antiga aba Discord)
- **Transmitir:** compartilha a tela com chat, com escolha de resolução e FPS, volume, troca de microfone, volume do mic e redução de ruído. Modos Padrão e Cinema.
- **Assistir juntos:** fila do YouTube com código da sala. Pausar, pular e avançar valem para todos, e cada pessoa tem o seu próprio volume. Dá para soltar o vídeo numa janelinha.
- **Navegador:** um navegador dentro do app. A **Janela solta** leva a mesma página, sem recarregar, para uma janelinha fixa por cima do jogo.
- **Música:**
  - Controla o Spotify (ou outro player do Windows): tocar e pausar, pular, aleatório, repetir, barra para pular trechos e volume só do app.
  - **Visuais da capa:** disco girando, barrinhas de som, toca-discos e capa quadrada.
  - **Letra sincronizada** com tamanho ajustável e efeitos (Karaokê, Neon, Onda, Máquina de escrever, Foco e 3D).
  - **Buscar** e **Playlists** do Spotify, com login oficial. Com Premium, a música toca direto.
  - **Mini player solto:** mostra só a música, só a letra, ou as duas, e pode ficar fixo e bem pequeno.

### Loja
- Planos e cupons, com pagamento por **Pix** (Mercado Pago). A key é liberada sozinha quando o pagamento cai.

### Config
- **Aparência:** 8 estilos (Neon, Cartoon, Vidro, Arcade, Minimal, Sakura, Cyber e 8-bit), todos com versão escura e clara. Cada estilo tem os seus sons.
- **Fundo:** imagem, GIF ou cor. GIFs param de animar com o app minimizado.
- **Música:**
  - Cor do player: do estilo, uma cor, RGB, fade ou a cor da capa da música.
  - **Fundo que dança com a música:** partículas, ondas ou aurora.
- Animações, perfil, status do Discord, privacidade e teclas, sistema, suporte e dados.

---

## Como usar no dia a dia

| Arquivo | O que faz |
|---|---|
| `Abrir Cliente.bat` | Abre o app do cliente pelo código, para testar |
| `Abrir Admin.bat` | Abre o Admin pelo código |
| `Gerar Admin exe.bat` | Gera o instalador do Admin |
| `Publicar atualizacao.bat` | Publica a versão nova do Cliente no GitHub; os clientes atualizam sozinhos |

> **Não rode `npm install`.** O Electron já fica em `node_modules`. O `.bat` de publicar pede o token do GitHub na hora e não salva ele em lugar nenhum.

### Para atualizar o projeto com um zip novo
1. Feche os apps.
2. Extraia o zip por cima da pasta e escolha **Substituir**.
3. Abra com `Abrir Cliente.bat` ou `Abrir Admin.bat`.

### Comandos (para quem usa terminal)

| Comando | O que faz |
|---|---|
| `npm start` | Abre o Cliente |
| `npm run admin` | Abre o Admin |
| `npm run build:client` | Gera o instalador do Cliente em `dist/cliente` |
| `npm run build:admin` | Gera o instalador do Admin em `dist/admin` |
| `npm run release` | Publica a versão nova do Cliente no GitHub |

---

## O que chega sozinho no cliente

- **Na hora, pelo Supabase:** textos, imagens, programas, status, notas de atualização, keys, bloqueios, horas adicionadas, planos e cupons.
- **Por atualização automática, pelo GitHub:** mudanças no código, como telas e macros novos. Depois de publicar, o app do cliente baixa sozinho e pede para reiniciar.

---

## Supabase

| Arquivo | Quando usar |
|---|---|
| `supabase/setup.sql` | Primeira instalação do banco |
| `supabase/atualizacao-X.sql` | Atualizações do banco; rode cada uma uma vez, na ordem das versões |
| `supabase/functions/pagamento` | Função do Pix (Mercado Pago, API de Orders) |

Para rodar um SQL: **SQL Editor → New query → colar o arquivo inteiro → Run**.

O pagamento usa o segredo `MP_ACCESS_TOKEN`, configurado só no Supabase (Edge Functions → Secrets). Ele nunca fica no app.

## Spotify

Login oficial (OAuth com PKCE), sem "client secret". O Client ID fica em `src/main/config.js`.

- O app no painel do Spotify precisa ter o Redirect URI `http://127.0.0.1:43821/callback` e a **Web API** marcada.
- Em modo de desenvolvimento, o Spotify libera só **5 contas**. Cada uma precisa ser adicionada em **User Management**.
- Tocar a música escolhida direto exige **Spotify Premium**. Sem Premium, o app abre a música no Spotify.
- Sem conectar a conta, o resto da Música funciona normal pelos controles do Windows: player, letra, visuais, volume e mini player.

---

## Estrutura

```
src/main/main.js          processo principal (Admin e Cliente)
src/main/config.js        endereço e chave pública do Supabase, Client ID do Spotify
src/main/tools.js         janelas das ferramentas e Atualizador do PC
src/main/music.js         música pelos controles do Windows, letra e capa
src/main/spotify.js       login, busca e playlists do Spotify
src/main/webpane.js       navegador da Sala e janela solta
src/main/macro/           macros (Fortnite) e scripts do Windows (.ps1)
src/renderer/app.js       interface principal (Início, Programas, Loja, Config)
src/renderer/admin.js     telas só do Admin (não vão no instalador do cliente)
src/renderer/call.js      Transmitir e chat da Sala
src/renderer/watch.js     Assistir juntos
src/renderer/web.js       Navegador
src/renderer/music.js     aba Música, visuais, efeitos da letra e fundo que dança
src/renderer/skins.css    estilos do app (layouts)
src/renderer/changelog.js notas de cada versão
supabase/                 banco de dados e função de pagamento
builder-client.json       instalador do Cliente (+ GitHub)
builder-admin.json        instalador do Admin
```

---

## Segurança

- A chave `publishable` que fica no app só deixa **ler o conteúdo** e **ativar ou conferir keys**. O resto é bloqueado pelo banco (RLS).
- Só contas que estão na tabela `admins` conseguem editar, gerar keys ou mexer nos clientes.
- **Nunca** coloque no app nem mande para ninguém:
  - a senha do banco;
  - a chave `secret` (service_role) do Supabase;
  - o token do Mercado Pago;
  - o token do GitHub;
  - o Client Secret do Spotify.
- Os macros não leem a memória dos jogos e não mexem em anti-cheat.
- O som do PC usado nos visuais e no fundo que dança serve só para desenhar: nada é gravado nem enviado.
