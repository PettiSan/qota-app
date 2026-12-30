# QOta?

App para Windows que lê as demos das suas partidas de CS2 e mostra onde você joga bem, onde perde round e o que treinar primeiro,
comparado com os outros 9 jogadores da partida. Tudo é calculado no seu computador.

## Baixar

| Arquivo | Para quem |
|---|---|
| [QOta-Setup.exe](https://github.com/PettiSan/qota-app/releases/latest/download/QOta-Setup.exe) | O jeito normal: instala e cria o atalho. |
| [QOta-Portable.zip](https://github.com/PettiSan/qota-app/releases/latest/download/QOta-Portable.zip) | Uma pasta, sem instalar. |

O guia completo é o `Leia-me.html`, na [página da versão mais recente](https://github.com/PettiSan/qota-app/releases/latest). O
`SHA256.txt`, no mesmo lugar, serve para conferir os arquivos.

## Instalar

1. Feche o CS2. Se você já tem o app, feche-o também.
2. Abra o `QOta-Setup.exe`. No fim, o app abre sozinho.
3. Cole o link do seu perfil da Steam, clique em **Buscar** e em **Salvar**. O app importa as suas demos e calcula.

**Aviso azul do Windows.** O app não tem assinatura digital, então pode aparecer "O Windows protegeu o computador". Só siga se você
baixou o arquivo por esta página: clique em **Mais informações** e em **Executar assim mesmo**.

**Versão portátil.** Antes de extrair, clique com o botão direito no `.zip`, abra **Propriedades**, marque **Desbloquear** e clique
em OK. Sem isso o app não abre. Se a opção não aparecer, está tudo certo. Extraia tudo para uma pasta nova e abra o `QOta.exe`.

## Atualizar

Quando há versão nova, o aviso aparece no menu do app. Feche o CS2 e clique em **Atualizar**: o app baixa, fecha, troca de versão e
abre de novo. Nada é baixado nem instalado sem o seu clique, e os seus dados continuam.

Tem o app antigo, "CS2 Analise"? Ele não se atualiza sozinho: feche-o e abra o `QOta-Setup.exe` uma vez.

## De onde vêm as demos

Tudo fica na tela **Importar partidas**: as demos salvas no seu CS2, a pasta Downloads (qualquer demo de CS2 em que você jogou), a
FACEIT pelo seu navegador e a Gamers Club (GC) pelo app.

## Anti-cheat

O QOta? não lê a memória do CS2, não coloca nada dentro do jogo, não controla o jogo e não trabalha enquanto você joga. Ele só
mexe na pasta do jogo para três coisas, sempre com o CS2 fechado:

1. ler as suas demos;
2. ler as imagens dos mapas e as coordenadas delas;
3. gravar a cópia de uma demo, quando você clica em **Copiar para o CS** (se a cópia falhar no meio, ele apaga o arquivo incompleto
   que acabou de criar).

Ele foi feito com esse cuidado, mas ninguém pode garantir risco zero: quem decide o que é permitido são a VAC, a FACEIT e a GC.
O download automático da GC pode contrariar as regras de uso do site.

## Privacidade

- Os seus dados ficam em `%LOCALAPPDATA%\cs2analise`, no seu computador. O app não envia as suas demos nem os seus números para
  ninguém. Desinstalar não apaga essa pasta.
- O app usa a internet só com o CS2 fechado. Sozinho, ele baixa os modelos 3D dos mapas, busca a data das partidas da FACEIT
  (pelo código de cada uma) e pergunta ao GitHub se há versão nova. Nessa pergunta vão a versão que você tem e um número
  sorteado para a instalação.
- O resto só com o seu clique: o perfil da Steam, os amigos, a lista da FACEIT, as janelas da Steam e da GC e o download da
  versão nova.
- O login da Steam e da GC fica guardado na mesma pasta. A senha é digitada na página do site, e o app não a vê. Não faça esse
  login em um computador que não é seu.

## Pedir ajuda

Mande para quem te passou o app a versão (no fim das Configurações), o que você clicou e uma foto da tela. O arquivo
`%LOCALAPPDATA%\cs2analise\log.txt` também ajuda, mas pode ter o seu nome de usuário do Windows: não o publique aqui.

## Licenças

As licenças dos programas de terceiros vão dentro do pacote, na pasta `licencas` (comece pelo `LEIAME.txt`). As imagens de armas,
granadas e mapas são da Valve. O QOta? não tem ligação com a Valve, a FACEIT nem a Gamers Club.
