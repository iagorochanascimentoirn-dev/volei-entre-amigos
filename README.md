# Vôlei Entre Amigos

Ferramenta de sorteio de times de vôlei: cada jogador tem uma nota, você marca quem veio,
escolhe quantos jogam por time e a página monta times aleatórios com médias equivalentes.

Identidade visual tirada do uniforme do time — preto, azul elétrico e branco.

## Onde está no ar

| Endereço | Quem consegue abrir | Como o elenco é guardado |
|---|---|---|
| https://iagorochanascimentoirn-dev.github.io/volei-entre-amigos/ | qualquer pessoa, sem conta | no aparelho de quem abre (+ link do grupo) |
| https://claude.ai/code/artifact/8d970a8e-ac5e-4401-acef-b92f0de3b7c5 | quem tem conta Claude e acesso à página | dentro da própria página, sincronizado entre todos |

As duas saem do **mesmo código**. A diferença é só o que o navegador permite em cada lugar
(ver [Onde os dados ficam](#onde-os-dados-ficam)).

## Como usar no dia do jogo

1. **Cadastre o elenco** — nome + nota de 0 a 10 (de meio em meio ponto).
   Para cadastrar todos de uma vez, abra *Colar lista pronta* e cole uma linha por jogador:
   `Damazio 8`, `Iago, 6.5`, `Renan 7`. Linha sem nota entra com 6.
2. **Marque quem veio** — a caixinha de cada linha (ou um toque no nome) liga e desliga a
   presença. Só quem está marcado entra no sorteio. Os botões *Marcar todos* / *Desmarcar*
   resolvem o começo da rodada.
3. **Escolha o tamanho do time** — 2 (dupla), 4, 6 (quadra) ou um número livre em *Outro*.
   O canto do card mostra o que vai sair: `3 times de 6 · 2 reservas`.
4. **Quem sobra**: por padrão fica de fora como reserva, sorteada sem olhar nota. Marcando
   *Distribuir quem sobrar nos times*, ninguém fica de fora e alguns times jogam com um a mais.
5. **Sortear times**. Não gostou? *Sortear de novo* embaralha tudo outra vez.
6. **Mande no grupo** com *Copiar times*.

Precisa de gente para pelo menos dois times — abaixo disso o botão fica desligado e a página diz o porquê.

## Os três botões de compartilhar

| Botão | Onde está | O que leva |
|---|---|---|
| **Copiar times** | card Times | só os nomes, sem nota e sem média — é o que vai pro grupo |
| **Com notas** | card Times | nomes, notas e a média de cada time — para quem organiza |
| **Copiar link do grupo** | card Elenco | um endereço que **embute o elenco e as notas** |

O *Copiar times* omite também a média do time, não só as notas individuais: a média entregaria
qual time é o mais forte, e daria para deduzir por eliminação quem puxou para baixo.

Já o link do grupo precisa carregar as notas — é com elas que a página sorteia. Então:
**link só para quem organiza; times pelo _Copiar times_ para todo mundo.**

Exemplo do que sai no *Copiar times*:

```
Vôlei Entre Amigos

Time A
  Iago
  Marina
  Bruno
  Renan
  Rafa
  Vitor

Time B
  Carla
  Ju
  Pedro
  Thiago
  Damazio
  Gabi

Fora
  Léo
```

Se a área de transferência estiver bloqueada (acontece em alguns navegadores), a página abre
uma caixa de texto já selecionada para copiar na mão.

## Como o sorteio equilibra

Cada sorteio roda **60 tentativas independentes** e fica com a melhor. Uma tentativa é:

1. **Embaralha** todo mundo que está presente (Fisher-Yates).
2. **Separa as reservas** (quando é o caso) de dentro do embaralhamento — sem olhar nota, para
   ninguém ficar de fora por ser ruim.
3. **Distribui em serpentina** por nota (o melhor para o time 1, o segundo para o time 2… e
   volta), com a ordem dos times embaralhada.
4. **Troca jogadores entre times** enquanto isso diminuir a diferença entre a maior e a menor
   média (busca local, até 60 rodadas de troca).
5. **Embaralha a ordem dentro do time**, para a lista não sair ranqueada por nota.

Entre tentativas igualmente equilibradas, a escolhida sai por sorteio — é isso que faz o mesmo
elenco render times diferentes a cada clique, sem perder o equilíbrio. O card de resultado mostra
a diferença entre o time mais forte e o mais fraco: em elenco de 12 a 15 pessoas ela costuma dar
**0,0**, e o ponto fica âmbar se passar de 0,5.

Notas iguais não são trocadas entre si (não mudaria nada), e o resultado guardado é um retrato do
momento: mexer numa nota depois não reescreve o sorteio que já saiu.

## Onde os dados ficam

A página tem três modos, e o indicador no topo diz em qual ela está:

| Indicador | Situação | O que acontece |
|---|---|---|
| **todo mundo vê esta lista** | aberta no claude.ai com permissão de escrita | cada mudança salva na própria página; as outras telas abertas se atualizam |
| **você está como convidado** | aberta no claude.ai só com leitura | dá para sortear, mas a mudança fica no aparelho |
| **só neste aparelho** | GitHub Pages ou qualquer outro lugar | elenco no `localStorage` do navegador |

Mensagens passageiras do modo compartilhado: *salvando para o grupo…* (as mudanças são agrupadas,
não sai uma gravação por tecla), *alguém salvou antes — atualizando…* (dois mexeram junto; vale a
versão que chegou primeiro e todas as telas recarregam nela) e *salvando com calma…* (gravações
demais; a página espaça sozinha em vez de insistir).

O que você estava digitando no campo de nome ou na caixa de colar lista sobrevive a essas
atualizações automáticas.

### O link com elenco embutido

O *Copiar link do grupo* gera algo assim:

```
https://iagorochanascimentoirn-dev.github.io/volei-entre-amigos/#e=eyJwIjpbWyJEYW1hemlvIiw5LDFdLFsiSWFnbyIsNi4...
```

Depois do `#e=` vai um JSON compacto em base64url: `{"p":[[nome,nota,presente],…],"t":por time,
"c":número livre,"s":distribuir sobra,"r":times,"b":reservas}`. Os times viajam como índices do
elenco, e só entram no link se todos ainda estiverem cadastrados. Com 12 jogadores e um sorteio
pronto, o endereço deu **393 caracteres** — cola no WhatsApp numa linha.

Quem abre esse link vê *"Elenco carregado pelo link: 12 jogadores"*, e o endereço se limpa em
seguida para não reimportar a cada F5 (o elenco já ficou salvo no aparelho).

## Como a página é feita

Arquivo único, sem dependência externa além das fontes do Google (Barlow Condensed nos títulos e
placar, Public Sans no texto, IBM Plex Mono nos números). Tema claro e escuro por tokens CSS,
seguindo o tema de quem abre.

A página é montada em quatro blocos, e é isso que permite a ela se republicar:

| Bloco | Papel |
|---|---|
| `<style id="css">` | todo o visual |
| `<template id="ui">` | o markup, clonado para `#app` no carregamento |
| `<script type="application/json" id="dados">` | o estado: elenco, configuração e último sorteio |
| `<script id="js">` | o app |

Para salvar, a função `docHtml()` remonta o documento inteiro a partir desses quatro blocos, com o
JSON novo no lugar do antigo, e chama `publish()` da capability `artifact` (contrato 0.2.19 do
runtime de Artifacts). O DOM renderizado **nunca** é serializado — o molde é o `<template>`, então
a página republicada sai idêntica à autorada, sem acumular sujeira de versão em versão. Isso foi
verificado: republicar duas vezes seguidas produz um documento byte a byte igual fora do bloco de dados.

Fora do claude.ai a capability não existe (`claude.use("artifact")` devolve `null`) e a mesma
página cai no `localStorage`. Nenhum código diferente, nenhuma build condicional.

Erros de gravação tratados um por um: `conflict` (não insiste — a tela recarrega na versão
vencedora), `not_writer`/`not_granted`/`not_declared`/`capability_disabled`/`capability_removed`
(vira convidado), `rate_limited` (dobra o intervalo, até 20s), `upstream_error` (uma nova tentativa
com atraso aleatório), `too_large` (avisa que o elenco não cabe).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | a página do GitHub Pages: documento completo, com `<head>`, ícone e `theme-color` |
| `fonte-artifact.html` | a mesma página sem `<!doctype>/<html>/<head>/<body>` — o formato que o Artifact embrulha |

`fonte-artifact.html` é a fonte da verdade; `index.html` é ela envolvida nas tags.

## Como alterar e publicar

1. Edite **`fonte-artifact.html`**.
2. Gere o `index.html`:

```bash
python3 - <<'PY'
s=open("fonte-artifact.html",encoding="utf-8").read()
i=s.index('<div id="app"></div>')
cabeca, corpo = s[:i].rstrip(), s[i:]
open("index.html","w",encoding="utf-8").write(
 '<!doctype html>\n<html lang="pt-BR">\n<head>\n<meta charset="utf-8">\n'
 '<meta name="viewport" content="width=device-width, initial-scale=1">\n'
 '<meta name="description" content="Cadastre o pessoal com nota, marque quem veio e sorteie times equilibrados de vôlei.">\n'
 '<meta name="color-scheme" content="light dark">\n'
 '<meta name="theme-color" content="#12A0E5">\n'
 '<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 32 32%22%3E%3Ctext y=%2226%22 font-size=%2226%22%3E%F0%9F%8F%90%3C/text%3E%3C/svg%3E">\n'
 + cabeca + '\n</head>\n<body>\n' + corpo.rstrip() + '\n</body>\n</html>\n')
PY
```

3. Teste antes de publicar (o Chrome sem interface serve bem):

```bash
google-chrome --headless --disable-gpu --no-sandbox --window-size=1180,1500 \
  --virtual-time-budget=6000 --screenshot=/tmp/shot.png "file://$PWD/index.html"
```

4. `git commit` e `git push` — o Pages publica sozinho em um ou dois minutos.
5. Publique a mesma fonte no artifact, **mantendo a URL** (`8d970a8e-…`) e o favicon 🏐.

> **Cuidado ao republicar o artifact:** o elenco vive dentro da página publicada. Se você
> publicar `fonte-artifact.html` como está, o bloco `id="dados"` vai vazio e o elenco cadastrado
> pelo grupo é apagado. Antes de publicar, leia a versão que está no ar, copie de lá o conteúdo do
> `<script type="application/json" id="dados">` para dentro da sua fonte, e só então publique.

O GitHub Pages não tem esse cuidado: lá o elenco nunca esteve no arquivo, e sim no aparelho de cada um.

## O que já foi testado

Tudo em Chrome sem interface, com a API de publicação simulada quando era o caso:

- **Equilíbrio**: 8 sorteios com 15 jogadores (notas de 3 a 9) em times de 6 — diferença 0,0 em
  todos, composição diferente em cada um.
- **Gravação em lote**: cadastrar 13 jogadores e sortear gerou **uma** publicação, não catorze.
- **Ida e volta**: o documento publicado reabre com elenco e sorteio intactos, e ao salvar de novo
  o shell sai idêntico — só os dados mudam.
- **Caminhos de falha**: convidado sem permissão, conflito de gravação, navegador sem a capability
  e limite de gravação — cada um com a mensagem certa e sem perder o que estava na tela.
- **Link do grupo**: gerado com 12 jogadores e reaberto na URL pública, carregando elenco, notas e times.
- **Aparência**: tema claro e escuro, e a página no tamanho de um celular (414px).

## Limites conhecidos e ideias

- **No link público não há sincronização**: cada aparelho tem seu elenco. Para o elenco ser
  realmente compartilhado fora do claude.ai seria preciso um servidor (um Worker gratuito
  resolveria) — decisão deixada para depois.
- **As notas viajam no link do grupo** e ficam visíveis na coluna do elenco de quem abre.
  Ideia levantada: um "modo discreto" que mascara as notas na tela até você tocar nelas.
- **O repositório é público** (exigência do Pages gratuito). Ele guarda só o código — nenhum nome
  ou nota de jogador está versionado aqui.
- Outras ideias que ficaram na mesa: posição do jogador (levantador, ponteiro) como restrição do
  sorteio, e histórico de quem já jogou junto para variar mais as combinações.
