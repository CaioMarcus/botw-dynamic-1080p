# BotW 1.9.0 — resolução dinâmica até 1080p

Cheat experimental para The Legend of Zelda: Breath of the Wild no Nintendo Switch, versão **1.9.0**, modo docked. O objetivo é elevar a resolução-base da cena de 1600 × 900 para 1920 × 1080, preservando a lógica de resolução dinâmica do jogo.

O autor do teste observou redução para aproximadamente 1020p em cenas pesadas usando Game Resolutions. Esta é uma observação inicial em um console, não uma validação completa de resolução, estabilidade ou compatibilidade em todos os cenários. A ferramenta mostra diferentes alvos de renderização, que precisam ser interpretados.

## Compatibilidade

- Title ID: `01007EF00011E000`
- Versão: `1.9.0` (v1114112)
- Build ID: `CD57B23FA4BBAD65803D9788C01821EE`
- Teste relatado: Switch, modo docked. Outras versões e o modo portátil não foram validados.

## Instalação e uso

Copie `atmosphere/` para a raiz do cartão SD. No gerenciador de cheats, habilite apenas uma opção por vez. Reinicie o jogo após alterar a opção: a mudança modifica uma instrução usada na configuração de vídeo, portanto a troca durante a partida não garante atualização imediata. A opção 900p restaura a instrução original; também é possível remover o cheat e reiniciar.

Confira se seu gerenciador salva os estados dos cheats entre reinícios. Confirme a resolução com um medidor de resolução interna e compare a mesma cena com as mesmas configurações. O valor de saída para a TV não comprova a resolução interna. Se encontrar falhas visuais, instabilidade ou tela preta, desative o cheat experimental, retorne à configuração original e reinicie.

## Como funciona

No executável `main` da build indicada, em `main + 0x12660C8`, a instrução ARM64 `F2E89908` carrega a metade superior do valor de ponto flutuante 1600.0; o cheat a substitui por `F2E89E08`, correspondente a 1920.0. O valor é usado na configuração da largura-base docked. A rotina de escala dinâmica permanece sem alteração direta. A instrução original foi conferida no executável da versão identificada; o comportamento completo e o uso de buffers ainda não foram exaustivamente validados.

Esses são códigos de patch de memória, não o código-fonte do jogo. Este repositório não inclui o executável, arquivos do jogo, chaves ou saves.

## Referências

- [Análise independente da rotina de resolução dinâmica da versão 1.9.0](https://git.dukantic.fr/dukantic/nxnative_patch/src/commit/6b0cffbb5e5c5f1b9e78937b2287f3a2273e1aae/dm/games/01007EF00011E000/README.md)
- [Status Monitor: documentação do Game Resolutions](https://github.com/masagrator/Status-Monitor-Overlay/blob/master/docs/modes.md)

Projeto não oficial, sem associação com a Nintendo.
