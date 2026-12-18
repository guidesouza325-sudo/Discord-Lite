# F7 Discord Lite — Preview 0.3 (perfil leve)

Prévia de interface para navegador e desktop Windows. O foco desta edição é evitar trabalho desnecessário em computadores modestos.

## Antes de começar
- Windows 10 ou 11 (64 bits)
- Node.js 20 ou superior instalado
- Internet durante a instalação das dependências

## Abrir no navegador (recomendado para economizar recursos)
1. Extraia o ZIP para uma pasta, por exemplo `C:\F7-Discord-Lite`.
2. Abra essa pasta no Explorador de Arquivos.
3. Clique na barra de endereço, digite `cmd` e pressione Enter.
4. No terminal que abrir, execute:

```bash
npm install
npm run dev
```

5. Abra no navegador o endereço `http://localhost:5173`.
6. Para encerrar, volte ao terminal e pressione `Ctrl + C`.

## Abrir como janela de aplicativo (Electron)
Com as dependências instaladas, execute:

```bash
npm run desktop:dev
```

A janela do F7 abrirá automaticamente. Para encerrar, feche a janela e/ou pressione `Ctrl + C` no terminal.

## Gerar os arquivos web
```bash
npm run build
```
Os arquivos finais serão colocados na pasta `dist`.

## Ajustes de baixo consumo nesta prévia
- Janela desktop inicial menor (1100 × 720).
- Renderização da janela limitada a 30 quadros por segundo.
- Sandbox e isolamento de contexto habilitados no Electron.
- Temporizadores em segundo plano permanecem limitados pelo Chromium.
- O navegador é a opção recomendada para testar e tende a evitar manter um runtime Electron separado.

## Limitações importantes
Esta é uma prévia visual. O chat é local e demonstrativo; ainda não existem contas reais, sincronização entre usuários, chamadas de voz/vídeo, compartilhamento de tela ou bots conectados. Essas funções exigirão backend e poderão aumentar o uso de RAM e rede quando estiverem ativas. Não é possível garantir um consumo fixo de memória: ele depende do navegador, do número de conversas, imagens e chamadas abertas.


Tema da versão 0.3: vermelho e preto, mantendo a estrutura original da interface.
