# SCREAM STAR

Jogo de ritmo na web, recriação feita por fã do **SCREAM STAR** original
(scream-star.com), o jogo promocional do álbum **POST HUMAN: NeX GEn** do
**Bring Me The Horizon**. Roda direto no navegador do celular, sem instalar
nada — e dá pra adicionar à tela de início pra jogar em tela cheia, como app.

## Como jogar

1. Toque em **START**.
2. Escolha a dificuldade: **CONNECTION**, **PURPOSE**, **EMPATHY** ou
   **CREATIVITY** (da mais fácil pra mais difícil).
3. No menu, escolha **QUICK PLAY** (música avulsa) ou **CAREER** (as 16
   faixas na ordem do álbum, com progresso salvo no aparelho).
4. Escolha seu personagem e a música na jukebox.
5. As caveiras descem em 4 pistas: **toque na pista no momento em que a
   caveira cruza o alvo**, no ritmo da música. Acerto no tempo certo vale
   **PERFECT**; um pouco fora, **GOOD**; deixar passar é **MISS** e quebra
   seu combo. Quanto maior o combo, maior o multiplicador de pontos.

São as **16 faixas do álbum**, cada uma com chart próprio nas 4
dificuldades. A música escolhida só é baixada quando você inicia a partida
(nunca as 16 de uma vez). Recordes e progresso ficam salvos no seu aparelho.

### No iPhone (tela cheia)

Abra o link no Safari → botão **Compartilhar** → **Adicionar à Tela de
Início**. Abrindo pelo ícone, o jogo roda em tela cheia, em retrato.

## Estrutura

- `index.html` — o jogo inteiro (canvas, sem dependências externas)
- `assets/` — sprites, fontes, vozes e sons de interface
- `charts/` — notas das 16 faixas × 4 dificuldades (JSON)
- `music/` — as 16 faixas em MP3 (96 kbps)
- `icon.png` / `apple-touch-icon.png` — ícone da tela de início
- `manifest.webmanifest` / `sw.js` — instalação como app e cache offline
  (músicas nunca entram no cache; são buscadas sob demanda)

Todos os caminhos são relativos: funciona na raiz de um domínio ou numa
subpasta (ex.: `usuario.github.io/SCREAM-STAR/`).

## Como publicar (GitHub Pages)

1. Crie um repositório **público** vazio (sugestão de nome: `SCREAM-STAR`),
   sem README/licença iniciais.
2. Suba **todo o conteúdo desta pasta** para a raiz do repositório
   (o `index.html` tem que ficar na raiz, não dentro de subpasta).
   - Upload pelo site: **Add file → Upload files**, arrastando as pastas.
     O GitHub aceita até **100 arquivos por vez** e **25 MiB por arquivo**
     no upload web — este pacote tem ~175 arquivos (maior arquivo ~5 MiB),
     então são pelo menos 2 levas, respeitando as pastas.
   - Ou via git: `git init`, `git add .`, `git commit`, `git push` —
     uma leva só, sem o limite de 100 arquivos.
3. No repositório: **Settings → Pages → Build and deployment →
   Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
4. Em 1–2 minutos o jogo fica no ar em
   `https://<usuario>.github.io/SCREAM-STAR/`.
5. Teste o link no celular (e adicione à tela de início) antes de divulgar.

Para atualizar depois: suba os arquivos alterados e **suba a versão do
cache** em `sw.js` (`scream-star-v12` → `v13`…), senão quem já abriu pode
continuar com assets antigos em cache. Se o ícone antigo persistir no
iPhone, apague o atalho da tela de início e adicione de novo.

## Aviso de direitos

Projeto de fã, **sem fins comerciais e para uso pessoal**. As músicas são
do álbum *POST HUMAN: NeX GEn*, do Bring Me The Horizon, e parte dos
sprites, fontes e sons vem do jogo promocional original — todo esse
material pertence aos seus respectivos detentores de direitos (banda,
gravadora e criadores do jogo). Este repositório não é afiliado nem
endossado por eles. Se você é detentor de algum direito sobre o conteúdo
e quer que ele saia do ar, é só pedir (issue ou contato com o dono do
repositório) que ele é removido.

> ⚠️ **Antes de publicar, saiba:** repositório público = qualquer pessoa
> pode ver e baixar as 16 faixas do álbum e os assets. Quem publica assume
> essa decisão — inclusive o risco de takedown por direitos autorais.
