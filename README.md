# Letra a Letra!

Jogo de festa da **Maya Tech** para adivinhar a palavra **letra por letra**:
a cada erro, o mascote **Teco** (tatu-bola laranja) se enrola —
“Enrolei!” — e ganha uma peça boba na carapaça (orelhas gigantes, nariz de
palhaço, óculos tortos, chapéu de festa, bigodão, gravata borboleta). Se
completar as seis, ele faz festa e a palavra aparece mesmo assim. Sem
morbidez, sem punição — feito para a família jogar junta, inclusive criança
em alfabetização.

Modo de jogo: **um celular só, offline**. Um celular fica com quem escreve e
o restante da família fala as letras; no carro, quem dirige só fala. Por
decisão do Marx (30/12/2026), o Letra a Letra! **não ganha modo online por
enquanto** — o formato de cada equipe no seu celular é do Dica a Dica! e do
Vetado!. O app é o produto.

## Estado atual (30/12/2026)

- **249 palavras** curadas em pt-BR, com emoji e dica falável.
- **13 categorias**: Família (Animal, Fruta, Natureza, Transporte,
  Desenho Animado, Casa, Cor, Brinquedo, Comida) e o clássico do Vetado!
  (**Pessoa, Lugar, Coisa, Ano**).
- **Modo Kids**: categorias de família, palavras curtinhas de até 5 letras,
  vogais destacadas, sempre sem tempo — pool de 80 palavras. Pessoa, Lugar,
  Coisa e Ano ficam escondidas no Kids.
- Cooperativo contra o app (meta de 100 pontos) ou 2 a 4 times.
- Tempo opcional: **Sem tempo**, 60, 90 ou 120 segundos, com bônus de
  rapidez quando há tempo. Dica com emoji grande e texto; chute da palavra
  inteira vale bônus.
- **Design clean** é princípio do jogo: uma decisão por tela; na partida, o
  Teco fica compacto e nada compete com a palavra e as letras. O Teco grande
  aparece na tela inicial e nas comemorações.
- Animações, confete, sons de efeito e voz pt-BR **sob demanda**: a voz só
  sai ao tocar nos ícones 🔊, ou com a opção de acessibilidade ligada nas
  Configurações (desligada por padrão).
- Conta de organização da Maya Tech na Play Console pronta, com identidade
  confirmada em 29/12/2026. O jogo ainda **não** foi publicado em loja; pela
  estratégia da família de jogos, ele é o **primeiro** a publicar, grátis e
  sem anúncio, depois da validação jogando.

## Voz do Teco

Quem fala é a voz do aparelho/navegador (`speechSynthesis`), **sem áudio
gravado**. O jogo escolhe a melhor voz pt-BR disponível no aparelho (vozes
naturais/online na frente; voz robótica só se não houver alternativa), fala
frases curtas e espera os sons de acerto/erro/festa terminarem para não falar
por cima.

**A voz não sai sozinha em nenhum comando**: ela só fala ao tocar num ícone
🔊 — “Ouvir a dica” na partida, o Teco (inicial, partida e fim), “Ouvir a
palavra” no fim da rodada e “Testar a voz do Teco” nas Configurações. Quem
quiser a leitura automática liga **Configurações → ♿ Ler em voz alta
automaticamente** (desligada por padrão); aí o Teco volta a ler a dica, a
letra tocada no Modo Kids e o resultado sozinho, mais devagar no Kids.

Limite honesto: a qualidade depende das vozes instaladas no celular. Se o
aparelho só tiver uma voz robótica em pt-BR, é ela que vai tocar — o jogo não
tem como inventar uma voz melhor sem gravar áudio próprio. Dá para conferir
qual voz foi escolhida (e ouvir o bordão) em **Configurações → Testar a voz
do Teco**. O interruptor **Som** desliga também a voz.

## Estrutura

```
www/index.html          o jogo completo (telas, lógica e as 249 palavras)
capacitor.config.ts     appId dev.mayatech.letraaletra, appName Letra a Letra!
resources/icon.svg      fonte do ícone (letras coloridas + tracinhos)
package.json            dependências do Capacitor
```

A pasta `android/` **não** está no repositório: ela é gerada localmente no
primeiro `npx cap add android`.

## Rodar no navegador (sem instalar nada de Android)

Abra `www/index.html` direto no navegador, ou sirva a pasta:

```powershell
npx serve www
```

E abra o endereço que ele mostrar (algo como `http://localhost:3000`).
É o jeito mais rápido de testar uma mudança no jogo.

## Modo online: não tem (por decisão)

O Letra a Letra! não tem servidor nem deploy: ele roda 100% no aparelho,
offline. O deploy na Cloudflare da família de jogos publica só o
Dica a Dica! e o Vetado! (a partir do repo do Dica a Dica!, pasta `online/`).
Se um dia o Letra a Letra! ganhar o formato de cada equipe no seu celular,
ele entra como módulo de regras na mesma infraestrutura de salas — mas isso
não está no plano atual.

## Gerar a APK de teste (Windows)

Pré-requisitos:

1. **Node.js 20 ou mais novo** (com npm) — confira com `node --version`.
2. **Android Studio** — traz o Android SDK e o JDK embutido. Na primeira
   abertura, deixe ele baixar o SDK padrão e aceite as licenças.
3. Um **celular Android** para instalar a APK.

> Gere a APK pelo **PowerShell do Windows**, na pasta do clone em
> `E:\Projects` (ou onde você clonar). O Android Studio do Windows não
> enxerga bem projeto dentro do filesystem do WSL.

```powershell
git clone https://github.com/marxros/letra-a-letra.git
cd letra-a-letra
npm install
npx cap add android    # só na primeira vez; cria a pasta android/
npx cap sync
npx cap open android
```

Espere o Gradle sincronizar na primeira abertura. Depois, no Android Studio:
**Build → Build App Bundle(s) / APK(s) → Build APK(s)**. A APK sai em
`android\app\build\outputs\apk\debug\app-debug.apk`.

Ícone e splash (opcional): exporte `resources/icon.png` de 1024×1024 a partir
de `resources/icon.svg` (e, se quiser, `resources/splash.png` de 2732×2732) e
rode `npm run assets` seguido de `npx cap sync`. Sem isso, o app sai com o
ícone padrão do Capacitor.

Para instalar: copie o `app-debug.apk` para o celular, toque no arquivo e
permita **fontes desconhecidas** para o app que abriu o arquivo. APK debug é
para teste em família, sem loja. Para a Play Store, o caminho é
**Build → Generate Signed App Bundle / APK**, com keystore guardada fora do
repo (o `.gitignore` já bloqueia `*.keystore`/`*.jks`), gerando o `.aab`
assinado.

## Atualizar o jogo depois de mudar algo

Edite `www/index.html` (o banco de palavras fica no objeto de categorias,
perto do fim do arquivo; cada palavra é uma linha com palavra, emoji e dica),
rode `npx cap sync` e gere a APK de novo, instalando por cima da anterior. Se
o Android recusar por assinatura diferente (APK anterior vinda de outra
máquina), desinstale o app e instale a nova.

Se mudar `capacitor.config.ts` (nome, appId), rode `npx cap sync` também;
appId novo = app novo para o Android.

## O que falta fazer para deixar tudo funcionando e publicar

### Para jogar agora

- [x] Jogo completo e jogável offline, com Modo Kids e opção Sem tempo.
- [ ] Validar jogando com a família e coletar o que travar (palavras
      repetidas, dificuldade, Modo Kids, voz, tempo) antes de pensar em
      loja. O modo online não entra aqui: foi decisão deixar o
      Letra a Letra! fora desse formato por enquanto.

### Antes de publicar na Play Store

- [x] Conta de organização da Maya Tech na Play Console criada, D-U-N-S
      obtido, taxa paga e identidade confirmada (29/12/2026).
- [ ] **Remover a categoria Desenho Animado** (23 palavras, 11 delas no pool
      do Modo Kids) antes de publicar, por usar personagens de terceiros.
      Decisão já tomada: ela fica só enquanto o jogo é da família.
- [ ] **Pesquisar o nome Letra a Letra! no INPI** (classes 9, 41 e 28
      primeiro, com busca radical e variantes fonéticas). Nome ainda não
      pesquisado; não afirmar disponibilidade.
- [ ] Revisar palavras com pessoas vivas e marcas, e garantir que ficha da
      loja, ícone e capturas não usem personagem nem marca de terceiros.
- [ ] Embutir as fontes (Fredoka/Archivo) em `www/` para o app ficar 100%
      offline; hoje elas vêm do Google Fonts e o primeiro carregamento pede
      internet (sem rede, entra a fonte do sistema e o jogo funciona igual).
      Vale abrir o app uma vez com rede antes de uma viagem longa.
- [ ] Persistir configurações, placar e memória de palavras entre aberturas
      do app (hoje fechar zera tudo).
- [ ] Ícone e splash finais gerados, capturas de tela e textos da ficha da
      loja, pensando em design clean também na ficha.
- [ ] Política de privacidade publicada em `mayatech.dev` (o jogo não coleta
      dados pessoais e não tem conta).
- [ ] Gerar o `.aab` assinado com keystore própria, guardar arquivo e senhas
      fora do repo, e conferir o target de Android exigido pela loja na
      época do envio.
- [ ] Formalizar a titularidade do jogo na Maya Tech (cessão/licença e
      registro da procedência das palavras).
- [ ] Publicar como família de jogos da Maya Tech, um de cada vez — o
      Letra a Letra! primeiro —, grátis e sem anúncio no começo;
      monetização só se houver tração.

### Depois, se validar

- [ ] iOS: `npx cap add ios` (compilar exige um Mac).
- [ ] Botão de dica extra durante a rodada e pacotes de palavras novos.
- [ ] Modo online na infraestrutura de salas da família, só se o Marx
      reabrir essa decisão.

## Problemas comuns

- **`cap: command not found`** — faltou o `npm install` na raiz, ou você está
  fora da pasta do clone.
- **`cap add android` diz que a plataforma já existe** — pule para
  `npx cap sync`. Para recomeçar, apague a pasta `android/` e rode de novo.
- **Gradle sync demora ou falha na primeira vez** — normal baixar bastante
  coisa; se falhar por rede, **File → Sync Project with Gradle Files**.
- **Celular bloqueia a instalação da APK** — é a permissão de fontes
  desconhecidas, por app que abre o arquivo, não global.
- **App abre com fonte diferente** — sem internet no primeiro carregamento,
  as fontes não baixam e entra a fonte do sistema.
- **Voz não fala** — por padrão ela só sai ao tocar nos ícones 🔊; para
  leitura automática, ligue **Configurações → ♿ Ler em voz alta
  automaticamente**. A fala usa a síntese de voz do aparelho; sem voz pt-BR
  instalada, o jogo segue sem voz.
