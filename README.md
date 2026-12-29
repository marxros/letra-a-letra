# Letra a Letra!

Jogo de adivinhar a palavra **letra por letra, sem forca**: a cada erro o
bonequinho ganha uma peça boba (orelhas gigantes, nariz de palhaço, óculos
tortos, chapéu de festa, bigodão, gravata borboleta). Se completar as seis,
ele faz careta e a palavra aparece com festa mesmo assim. Sem morbidez, sem
punição — feito para a família jogar junta, inclusive criança em
alfabetização (Modo Kids: palavras curtinhas, vogais destacadas, sem tempo).
O mascote é o **Teco**, o tatu-bola laranja: errou, ele enrola (“Enrolei!”)
e ganha a peça boba na carapaça.

- **249 palavras** curadas em pt-BR, com emoji e dica falável
- **13 categorias**: Família (Animal, Fruta, Natureza, Transporte,
  Desenho Animado, Casa, Cor, Brinquedo, Comida) e o clássico do Vetado!
  (**Pessoa, Lugar, Coisa, Ano**)
- Cooperativo contra o app (meta de 100 pontos) ou 2 a 4 times
- Tempo para acertar opcional (60/90/120 s) com bônus de rapidez
- Animações, confete, sons de efeito e voz pt-BR **só ao tocar nos
  ícones 🔊** (ou com a acessibilidade ligada, ver abaixo)

O jogo é um app web em `www/index.html` (HTML/CSS/JS puro, sem build)
embrulhado com [Capacitor](https://capacitorjs.com/) para virar app Android
de verdade. Mesmo padrão do
[vetado-app](https://github.com/marxros/vetado-app).

## Voz do Teco

Quem fala é a voz do aparelho/navegador (`speechSynthesis`), **sem áudio
gravado**. O jogo escolhe a melhor voz pt-BR disponível no aparelho
(vozes naturais/online, Google e Microsoft na frente; voz robótica só se
não houver alternativa), fala frases curtas e espera os sons de
acerto/erro/festa terminarem para não falar por cima.

**A voz não sai sozinha em nenhum comando** (decisão de 2026-12-28): ela
só fala ao tocar num ícone 🔊 — "Ouvir a dica" na partida, o Teco
(inicial, partida e fim), "Ouvir a palavra" no fim da rodada e "Testar a
voz do Teco" nas Configurações. Quem quiser a leitura automática liga
**Configurações → ♿ Ler em voz alta automaticamente** (desligada por
padrão); aí o Teco volta a ler a dica, a letra tocada no Modo Kids e o
resultado sozinho, mais devagar no Kids.

Limite honesto: a qualidade depende das vozes instaladas no celular. Se o
aparelho só tiver uma voz robótica em pt-BR, é ela que vai tocar — o jogo
não tem como inventar uma voz melhor sem gravar áudio próprio. Dá para
conferir qual voz foi escolhida (e ouvir o bordão) em
**Configurações → Testar a voz do Teco**. O interruptor **Som** desliga
também a voz.

## Estrutura

```
www/index.html          o jogo completo (telas, lógica e as 249 palavras)
capacitor.config.ts     appId dev.mayatech.letraaletra, appName Letra a Letra!
resources/icon.svg      fonte do ícone (letras coloridas + tracinhos)
package.json            dependências do Capacitor
```

A pasta `android/` **não** está no repositório: ela é gerada localmente no
primeiro `npx cap add android`. Isso mantém o repo enxuto enquanto o projeto
é validado. Quando formos publicar na Play Store, vale decidir se ela entra
no repo.

## Rodar no navegador (sem instalar nada de Android)

Abra `www/index.html` direto no navegador, ou sirva a pasta:

```powershell
npx serve www
```

E abra o endereço que ele mostrar (algo como `http://localhost:3000`).
É o jeito mais rápido de testar uma mudança no jogo.

## Pré-requisitos para gerar a APK (Windows)

1. **Node.js 20 ou mais novo** (com npm) — confira com `node --version`.
2. **Android Studio** — ele traz o Android SDK e o JDK embutido. Na primeira
   abertura, deixe ele baixar o SDK padrão (aceite as licenças).
3. Um **celular Android** para instalar a APK (cabo USB só é necessário se
   quiser rodar direto do Android Studio; para instalar o arquivo `.apk`,
   basta copiar para o celular).

> **Windows ou WSL?** Gere a APK pelo **PowerShell do Windows**, na pasta do
> clone em `E:\Projects` (ou onde você clonar). O Android Studio do Windows
> não enxerga bem projeto dentro do filesystem do WSL, e o `cap open android`
> de dentro do WSL não abre o Android Studio do Windows. Os comandos abaixo
> são PowerShell.

## Passo a passo: gerar a APK de teste (debug)

### 1. Clone e instale as dependências

```powershell
git clone https://github.com/marxros/letra-a-letra.git
cd letra-a-letra
npm install
```

### 2. Gere o projeto Android (só na primeira vez)

```powershell
npx cap add android
npx cap sync
```

O `cap add android` cria a pasta `android/` a partir do
`capacitor.config.ts`. O `cap sync` copia o `www/` para dentro dela.

### 3. (Opcional) Ícone e splash

O `resources/icon.svg` é a fonte do ícone. Para gerar os ícones do Android a
partir dele, exporte um `resources/icon.png` de 1024×1024 em qualquer editor
(e, se quiser splash, um `resources/splash.png` de 2732×2732) e rode:

```powershell
npm run assets
npx cap sync
```

Sem isso, o app sai com o ícone padrão do Capacitor — funciona igual, só
fica genérico na tela inicial. Para a viagem, pode pular.

### 4. Abra no Android Studio

```powershell
npx cap open android
```

Na primeira abertura ele sincroniza o Gradle e baixa dependências — pode
demorar alguns minutos. Espere a barra de progresso terminar antes de
compilar.

### 5. Gere a APK

No Android Studio: menu **Build → Build App Bundle(s) / APK(s) → Build
APK(s)**.

Quando terminar, aparece uma notificação com **locate** — ou pegue direto em:

```
android\app\build\outputs\apk\debug\app-debug.apk
```

Alternativa por linha de comando, sem abrir o Android Studio (precisa do
`JAVA_HOME` apontando para o JDK do Android Studio e do SDK instalado):

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
cd android
.\gradlew.bat assembleDebug
cd ..
```

A APK sai no mesmo caminho acima.

### 6. Instale no celular

1. Copie o `app-debug.apk` para o celular (cabo, WhatsApp para si mesmo,
   Drive, o que for mais rápido).
2. Toque no arquivo no celular. O Android vai pedir permissão para instalar
   de **fontes desconhecidas** para o app que você usou para abrir o arquivo
   (Arquivos, WhatsApp etc.) — permita só para esse app e confirme.
3. Abra o **Letra a Letra!** na tela inicial e jogue. Ele funciona offline
   (a única exceção são as fontes, ver Pendências).

> APK **debug** é para teste em família: instala sem assinatura própria e
> sem loja. Para publicar na Play Store um dia, o caminho é **Build →
> Generate Signed App Bundle / APK**, criar uma keystore (guardar arquivo e
> senhas fora do repo — o `.gitignore` já bloqueia `*.keystore`/`*.jks`) e
> gerar o `.aab` assinado. Não é necessário agora.

### Rodar direto no celular pelo Android Studio (opcional)

Com depuração USB ativada no celular (Configurações → Opções do
desenvolvedor → Depuração USB) e o cabo conectado, selecione o aparelho no
topo do Android Studio e clique em **▶ Run**. Ele compila, instala e abre o
app de uma vez — bom para iterar rápido.

## Atualizar o jogo depois de mudar algo

Edite `www/index.html` (o banco de palavras fica no objeto de categorias,
perto do fim do arquivo; cada palavra é uma linha com palavra, emoji e dica)
e rode:

```powershell
npx cap sync
```

Isso copia o web atualizado para dentro do projeto Android. Depois gere a
APK de novo (passo 5) e instale por cima da anterior — o Android atualiza
sem desinstalar. Se ele recusar por assinatura diferente (acontece se a APK
anterior veio de outra máquina), desinstale o app e instale a nova.

Se um dia mudar `capacitor.config.ts` (nome, appId), rode `npx cap sync`
também; appId novo = app novo para o Android, então trate como instalação
do zero.

## Problemas comuns

- **`cap: command not found` / `npx cap` não acha nada** — faltou o
  `npm install` na raiz do projeto, ou você está fora da pasta do clone.
- **`cap add android` diz que a plataforma já existe** — a pasta `android/`
  já foi gerada; pule para o `npx cap sync`. Para recomeçar do zero, apague
  a pasta `android/` e rode o `cap add` de novo (ela é gerada, não tem nada
  seu dentro, exceto ícone/splash gerados e assinatura de release, se um
  dia configurar).
- **Android Studio pede para aceitar licenças do SDK** — aceite; se travar,
  feche e abra de novo, ele retoma o download.
- **Gradle sync demora ou falha na primeira vez** — normal baixar bastante
  coisa na primeira abertura. Se falhar por rede, menu **File → Sync Project
  with Gradle Files** tenta de novo.
- **`JAVA_HOME` inválido ao usar `gradlew.bat`** — aponte para o JDK embutido
  do Android Studio, como no passo 5, ou simplesmente gere a APK pelo menu
  do Android Studio, que não precisa disso.
- **Celular bloqueia a instalação** — é a permissão de fontes desconhecidas
  do passo 6; ela é por app que abre o arquivo, não global.
- **App abre com fonte diferente da esperada** — sem internet no primeiro
  carregamento, as fontes do Google Fonts não baixam e entra a fonte do
  sistema. O jogo funciona igual (ver Pendências).
- **Voz não fala** — primeiro: ela só sai ao tocar nos ícones 🔊 (ou com
  a acessibilidade "Ler em voz alta automaticamente" ligada). A fala usa
  a síntese de voz do aparelho; se o
  celular não tiver voz pt-BR instalada (Configurações → Acessibilidade →
  Saída de texto para voz), o jogo segue sem voz. Confira o som nas
  configurações do próprio jogo também.

## Pendências conhecidas

- As fontes (Fredoka/Archivo) ainda vêm do Google Fonts via CDN, então o
  primeiro carregamento pede internet; sem rede, o jogo abre com fonte do
  sistema. Melhoria futura: embutir as fontes em `www/` para o app ficar
  100% offline — importante antes de uma viagem longa sem sinal.
- Configurações e placar valem só enquanto o jogo estiver aberto; fechar e
  reabrir zera. Persistência fica para depois da validação jogando.
- iOS depois: `npx cap add ios` (compilar exige um Mac).
