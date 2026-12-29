# Amon Manager

Programa para Windows que abre seus clients do AmonOT, loga seus chars, avisa quando um cai e liga o cavebot de cada um.

## Baixar

**[Baixar o instalador (versão 1.3.0)](https://github.com/eemb/amon-manager/raw/main/AmonManager-Instalar.exe)**

Versão de teste: se algo der errado, conte o que aconteceu e mande o arquivo criado em **Configurações > Enviar diagnóstico**.

O Windows pode mostrar "O Windows protegeu o computador", porque o programa ainda não tem assinatura digital. Se você baixou desta página, clique em **Mais informações** e depois em **Executar assim mesmo**. O instalador não pede administrador.

## Primeira vez

1. No client do AmonOT, entre uma vez em cada conta com **Remember Email/Password** marcado.
2. Abra o Amon Manager e clique em **Adicionar chars**. Solte o mouse enquanto ele lê a lista.
3. Marque os chars e clique em **Salvar e logar**.
4. Em **Gerenciar > Configurar cavebots**, escolha o script de cada char.

Depois disso, é só abrir e clicar em **Logar todos**.

## O que ele faz
- Loga os chars que você escolher, de uma ou mais contas salvas no client.
- Mostra quem está online, quem caiu e quem está com o cavebot ligado.
- Acha o script na lista do client, dá Load e liga. Para trocar, clique no nome do script no painel.
- Reloga os chars depois do server save.
- Auto-reconnect: reloga quem cair ou morrer. Vem desligado; ligue em **Configurações**.
- Mostra o level de cada char e avisa quando ele chega no 2.000, com som, destaque na tela e, se você quiser, mensagem no Telegram. O level do aviso é você quem escolhe.
- Fecha ou reinicia todos os clients de uma vez, esperando os chars saírem do combate.
- Quando precisa de você (login recusado, jogo desatualizado, servidor fora), avisa com som e diz o que fazer.

## Aviso de level no Telegram
1. No Telegram, abra o **@BotFather**, mande `/newbot` e copie o token que ele enviar.
2. Abra o seu bot, aperte **Iniciar** e mande um "oi".
3. No Amon Manager, vá em **Gerenciar > Aviso de level**, cole o token e clique em **Conectar**.

Quando o aviso chegar, responda qualquer coisa ao bot para ele parar de repetir. O token fica guardado só no seu PC. Não passe para ninguém.

## O que ele não faz
- Não pede nem guarda seu e-mail e sua senha. O login usa o que o próprio client já lembra. Para saber qual conta é qual, ele mostra o e-mail no client por um instante e esconde de novo.
- Não lê a memória do jogo nem altera o client.

## Requisitos
Windows 10 ou 11 e o client do AmonOT instalado. Use só com as suas próprias contas.

Projeto feito por jogador, sem ligação oficial com o AmonOT.
