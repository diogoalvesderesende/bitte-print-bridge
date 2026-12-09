# Bitte Print Bridge

O Print Bridge é uma pequena aplicação para o computador do restaurante. Liga esse computador às impressoras de talões e imprime os talões da cozinha e as faturas que pedes no [Bitte](https://joinbitte.com), sem janela de impressão.

Funciona com impressoras ligadas por cabo USB ao computador e com impressoras de rede (cabo ou Wi-Fi), ao mesmo tempo.

## Descarregar

**[Descarregar o Print Bridge para Windows](https://github.com/diogoalvesderesende/bitte-print-bridge/releases/latest/download/BittePrintBridge.exe)**

Para Windows 10 e 11 (64 bits). Por agora não há versão para Mac.

## Antes de começar

- Um computador com Windows que fique ligado durante o serviço. De preferência, o que tem a impressora ligada por cabo.
- Internet nesse computador.
- Uma impressora térmica de talões de 80 mm ou 58 mm, ligada por cabo USB a esse computador ou ao mesmo router.
- Acesso a Definições no Bitte, para pedir o código que liga o computador.

## Instalar

1. No computador que está ao lado da impressora, descarrega o ficheiro com o botão acima.
2. Se o browser avisar que o ficheiro não é habitual, escolhe mantê-lo. No Edge: carrega nos três pontos ao lado da transferência, depois em «Manter» e, se pedir, em «Mostrar mais» e «Manter mesmo assim».
3. Abre o ficheiro. Se aparecer «O Windows protegeu o seu PC», carrega em «Mais informações» e depois em «Executar mesmo assim». O Windows mostra este aviso em programas que ainda conhece pouco.
4. O Print Bridge instala-se sozinho. Fica no teu utilizador do Windows (não pede direitos de administrador), arranca sempre que entras no Windows e cria o atalho «Bitte Print Bridge» no ambiente de trabalho e no menu Iniciar.

Se o computador tiver vários utilizadores do Windows, instala no que fica com a sessão aberta durante o serviço.

## Ligar ao Bitte

1. Depois de instalar, abre-se no browser a página do Print Bridge a pedir um código.
2. No Bitte, vai a Definições › Impressão e toca em «Adicionar impressora». Segue os passos até aparecer um código de 6 dígitos. O código serve durante 10 minutos.
3. Escreve o código na página do Print Bridge e carrega em «Ligar».
4. A página mostra «Pronto a imprimir» e as impressoras que encontrou. No Bitte, a impressora aparece como ligada.

Podes fechar a página. O Print Bridge continua a trabalhar, sem janela.

### Se já tinhas o Print Bridge antigo

Instala o novo da mesma maneira. Fica com a mesma ligação ao Bitte, por isso não precisas de código novo. Também fecha a janela preta da versão antiga e tira os atalhos antigos. Se abriste a versão antiga à mão noutra janela, fecha essa janela.

## Ver o estado

Abre o atalho «Bitte Print Bridge» no ambiente de trabalho ou no menu Iniciar. Abre-se a página com:

- **Pronto a imprimir**: está ligado ao Bitte e à espera de talões.
- **A ligar ao Bitte…**: acabou de arrancar.
- **Sem ligação ao Bitte**: o computador não chega à internet (ver em baixo).
- Os últimos trabalhos:
  - **Impresso**: saiu.
  - **Não saiu**: nada chegou à impressora. Podes mandar outra vez.
  - **Pode ter saído**: vê na impressora antes de repetir, para não sair duas vezes.

## Se deixar de imprimir

**O Bitte diz que o computador está desligado.** Confirma que o computador está ligado e com a sessão aberta. Abre o atalho «Bitte Print Bridge»: se não estava a correr, arranca e abre a página.

**A página diz «Sem ligação ao Bitte».** Confirma a internet do computador, por exemplo abrindo um site. O Print Bridge volta a tentar sozinho e, quando a ligação voltar, imprime o que ainda estiver à espera.

**A página pede um código.** O computador foi desligado no Bitte. No Bitte, vai a Definições › Impressão, pede um código novo e escreve-o na página.

**A página diz «Pronto a imprimir», mas a impressora não imprime.**

- Confirma que a impressora está ligada, com papel e com a tampa fechada.
- Confirma o cabo USB ou o cabo de rede.
- Na página, carrega em «Procurar impressoras» e vê se ela aparece na lista.
- Uma impressora de rede tem de estar ligada ao mesmo router que o computador.

**Deixa de imprimir quando o computador fica parado.** O Windows pode estar a pôr o computador a dormir. Nas definições de energia do Windows, escolhe que o computador nunca suspende enquanto está ligado à corrente.

**Continua sem imprimir.** Reinicia o computador. Se mesmo assim não imprimir, fala com o apoio do Bitte.

## Desinstalar

1. Carrega nas teclas Windows + R.
2. Cola esta linha e carrega em Enter:

   ```
   "%LOCALAPPDATA%\Programs\BittePrintBridge\BittePrintBridge.exe" --uninstall
   ```

3. O Print Bridge para e deixa de arrancar com o Windows. Os atalhos desaparecem.

Para o tirar de vez, apaga as pastas `%LOCALAPPDATA%\Programs\BittePrintBridge` e `%LOCALAPPDATA%\BittePrintBridge`.

## Segurança e privacidade

- O Print Bridge só fala com o Bitte, por uma ligação cifrada, e com as impressoras da rede do restaurante.
- Para encontrar impressoras de rede, só verifica quem responde na porta 9100. Não envia nada a essas máquinas.
- A página do Print Bridge só abre no próprio computador e usa uma chave nova sempre que arranca.
- Não precisa de direitos de administrador.
- O programa fica em `%LOCALAPPDATA%\Programs\BittePrintBridge`. As definições e o registo (`bridge.log`) ficam em `%LOCALAPPDATA%\BittePrintBridge`.

Para confirmar que o ficheiro é o original, compara a soma SHA-256 da release (`SHA256SUMS.txt`) com a do ficheiro que descarregaste. No PowerShell:

```
Get-FileHash .\BittePrintBridge.exe -Algorithm SHA256
```

## Licença

© Bitte. Podes descarregar e usar o Print Bridge com o teu restaurante no Bitte. Não é software livre.
