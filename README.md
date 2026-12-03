# Camada 8

Jogo 3D em primeira pessoa para aprender redes de computadores de verdade, da crimpagem do cabo ao certificado TLS.

Você está sozinha, ou sozinho, com um alicate, um rack e uma cidade inteira que depende de você. Não tem colega, chefe nem cliente em cena: só você e os equipamentos. E os equipamentos têm opinião.

> A camada 8 do modelo OSI é a do usuário. Neste jogo, ela é você.

## Estado

Modo guiado: cada dia é uma sequência de passos curtos. O jogo diz em uma frase o que fazer e por quê, uma seta laranja marca o objeto certo na sala em 3D, e o E faz o passo. Nas escolhas (cores do cabo, transceptor, canal), o erro vem explicado. O jogo está completo: os oito atos, do prólogo ao ponto de troca, com 134 dias que passam por todo o currículo, da camada física à segurança. Cada camada tem o seu motor de simulação, e o terminal e o menu de ações mostram o que acontece de verdade em cada pacote. O documento de desenho está em [DESENHO.md](DESENHO.md), e a auditoria de cobertura, subseção por subseção, em [AUDITORIA.md](AUDITORIA.md).

## Rodar

```
npm install
npm run dev
npm test
```

Os testes trazem um robô que resolve cada dia digitando no terminal, e um conjunto de armadilhas que precisam falhar do jeito que o manual explica.

## Tecnologia

TypeScript, Vite e Three.js, publicado no GitHub Pages.

## Créditos

- Móveis, objetos e texturas dos lugares em 3D (galpão, rua, central telefônica, escola, data center, sala dos servidores, cabine do estádio e centro de operações): [Poly Haven](https://polyhaven.com/), licença [CC0](https://polyhaven.com/license), convertidos para GLB com Draco e texturas WebP. Ficam em `public/ambiente`.
- Efeitos sonoros: sintetizados no navegador com a Web Audio API (osciladores, ruído filtrado e envelopes), em `src/som`. O botão no canto de baixo à direita liga e desliga, ajusta o volume e tem o modo só efeitos, sem música.
- Músicas, todas com licença CC0, do [OpenGameArt](https://opengameart.org/), em `public/musica`:
  - capa e mapa: Party Sector, de Joth;
  - ato 0: Chill lofi inspired (loop edit), de omfgdude, com o loop de qubodup;
  - ato 1: Midnight Drive, de congusbongus;
  - ato 2: Bossa Nova (8bit Bossa), de Joth;
  - ato 3: Sunflower Valley, de isaiah658;
  - ato 4: Robotic City, de section31;
  - ato 5: Contemplation, de Joth;
  - ato 6: Fever Stadium, de MintoDog;
  - ato 7: Loop: Anticipation, de yd.

Powered by Mariana BS.
