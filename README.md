# BotW 1.9.0 — resolução dinâmica até 1080p

Experimental dynamic 1080p resolution cheat for The Legend of Zelda: Breath of the Wild 1.9.0 on Nintendo Switch.

Cheat experimental para The Legend of Zelda: Breath of the Wild no Nintendo Switch, versão **1.9.0**, modo docked. O objetivo é elevar a resolução-base da cena de 1600 × 900 para 1920 × 1080, preservando a lógica de resolução dinâmica do jogo.

O autor do teste observou redução para aproximadamente 1020p em cenas pesadas usando Game Resolutions. Esta é uma observação inicial em um console, não uma validação completa de resolução, estabilidade ou compatibilidade em todos os cenários. A ferramenta mostra diferentes alvos de renderização, que precisam ser interpretados.

## Compatibilidade

- Title ID: `01007EF00011E000`
- Versão: `1.9.0` (v1114112)
- Build ID: `CD57B23FA4BBAD65803D9788C01821EE`
- Teste relatado: Switch, modo docked. Outras versões e o modo portátil não foram validados.

## Instalação e uso

1. Copie a pasta `atmosphere/` deste repositório para a raiz do cartão SD, juntando-a à pasta existente. O arquivo deve ficar em `atmosphere/contents/01007EF00011E000/cheats/CD57B23FA4BBAD65.txt`.
2. Abra o jogo em modo docked e, no EdiZon ou outro gerenciador de cheats, habilite **EXPERIMENTAL Docked 1080p dynamic**. Deixe a opção de 900p desligada.
3. Feche o jogo pelo menu HOME e abra-o novamente. O gerenciador deve salvar o estado do cheat entre reinícios para que ele possa ser aplicado na inicialização.
4. Para comparar com o original, desligue o cheat de 1080p, habilite **Docked 900p dynamic - original code** e reinicie o jogo. Nunca habilite os dois simultaneamente: eles escrevem no mesmo endereço.

A mudança modifica uma instrução usada na configuração de vídeo, portanto a troca durante a partida não garante atualização imediata. A opção 900p restaura a instrução original; também é possível desativar ou remover os cheats e reiniciar.

Confira se seu gerenciador salva os estados dos cheats entre reinícios. Para avaliar o resultado, abra **Status Monitor → Other → Game Resolutions** com o SaltyNX funcionando e compare os valores de Depth e Viewport na mesma cena com as mesmas configurações. O menu apresenta candidatos, incluindo buffers de outras etapas gráficas; um valor isolado de 1920 × 1080 não comprova a resolução interna. Observe também se os candidatos mudam em cenas pesadas. Se encontrar falhas visuais, instabilidade ou tela preta, desative o cheat experimental, retorne à configuração original e reinicie.

## Como funciona

No executável `main` da build indicada, em `main + 0x12660C8`, a instrução ARM64 `F2E89908` carrega a metade superior do valor de ponto flutuante 1600.0; o cheat a substitui por `F2E89E08`, correspondente a 1920.0. O valor é usado na configuração da largura-base docked. A rotina de escala dinâmica permanece sem alteração direta. A instrução original foi conferida no executável da versão identificada; o comportamento completo e o uso de buffers ainda não foram exaustivamente validados.

Esses são códigos de patch de memória, não o código-fonte do jogo. Este repositório não inclui o executável, arquivos do jogo, chaves ou saves.

## Referências

- [Análise independente da rotina de resolução dinâmica da versão 1.9.0](https://git.dukantic.fr/dukantic/nxnative_patch/src/commit/6b0cffbb5e5c5f1b9e78937b2287f3a2273e1aae/dm/games/01007EF00011E000/README.md)
- [Status Monitor: documentação do Game Resolutions](https://github.com/masagrator/Status-Monitor-Overlay/blob/master/docs/modes.md)

Projeto não oficial, sem associação com a Nintendo.
