<p align="center">
  <a href="https://luispereiralabs.com/projetos/omg-zombies.html"><img src="https://luispereiralabs.com/assets/omg-zombies/page-cover.webp" alt="Capa do projeto OMG Zombies" width="100%"></a>
</p>

<h1 align="center">OMG Zombies</h1>

<p align="center">Ei! O que se passa? Acordei estranho...</p>

<p align="center">
  <a href="https://slimchi.itch.io/omg-zombies"><img src="https://img.shields.io/badge/Descarregar_no_itch.io-b31ccf?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Descarregar no itch.io"></a>
  <a href="https://luispereiralabs.com/projetos/omg-zombies.html"><img src="https://img.shields.io/badge/Ver_no_portfolio-392358?style=for-the-badge" alt="Ver no portfolio"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MonoGame-392358?logo=monogame&logoColor=03e9f4" alt="MonoGame">
  <img src="https://img.shields.io/badge/C%23-392358" alt="C#">
</p>

## Sobre o projeto

Um vírus zombie escapou de um laboratório e espalhou-se muito depressa. Felizmente, há uma cura: precisas de 3 doses para te salvares.

OMG Zombies é um jogo de plataformas 2D com 3 níveis. Apanhas as poções da cura enquanto foges dos zombies, sempre contra o relógio.

| Ano | 2022 |
| :-- | :-- |
| **Plataforma** | Windows |
| **Contexto** | Projeto universitário de Técnicas de Desenvolvimento de Videojogos, Licenciatura em Engenharia em Desenvolvimento de Jogos Digitais, Instituto Politécnico do Cávado e do Ave |
| **Equipa** | Ademar Valente, Luís Pereira |

## Imagens

<p align="center">
  <img src="https://luispereiralabs.com/assets/omg-zombies/1.webp" alt="Início da história" width="49%">
  <img src="https://luispereiralabs.com/assets/omg-zombies/2.webp" alt="Nível 1" width="49%">
  <img src="https://luispereiralabs.com/assets/omg-zombies/3.webp" alt="Nível 2" width="49%">
  <img src="https://luispereiralabs.com/assets/omg-zombies/4.webp" alt="Nível 3" width="49%">
</p>

## Como jogar

1. Recolhe as poções da cura.
2. Foge dos zombies.
3. Chega ao abrigo antes de o tempo acabar.

| Ação | Tecla |
| :-- | :-- |
| Andar | <kbd>A</kbd> <kbd>D</kbd> ou setas |
| Saltar | <kbd>W</kbd> ou <kbd>Espaço</kbd> |
| Avançar na história | <kbd>Espaço</kbd> |

## Como executar

Precisas do [Visual Studio](https://visualstudio.microsoft.com) 2019 ou superior, com a extensão do [MonoGame](https://docs.monogame.net) e o .NET Core 3.1.

1. Clona o repositório:

   ```sh
   git clone https://github.com/luispereira1999/omg-zombies.git
   ```

2. Abre `OMG Zombies.sln` no Visual Studio.
3. Executa o projeto.

## Estrutura

```
OMG Zombies.sln
OMG Zombies/
├── Content/          imagens, sons, letras e níveis
├── Scripts/
│   ├── Effects/      animações
│   ├── Managers/     níveis, mapa, câmara e teclado
│   ├── Scenes/       menu, história, jogo e créditos
│   ├── Sprites/      jogador, zombies, poções e blocos
│   ├── UI/           botões, imagens, textos e janelas
│   └── Utils/        funções auxiliares
└── Game1.cs          entrada do jogo
```

## Regras do código

- O código escreve-se em inglês, com variáveis em *camel case*. Os comentários são em português.
- Cada ficheiro, classe e função começa com uma descrição.
- Todas as funcionalidades novas têm de ser testadas.

## Licença

Código disponível com a licença [MIT](LICENSE).
