# Endless Runner Game

**Jogo 3D estilo Endless Runner desenvolvido em Unity 6 (C#) com geração contínua de pista, obstáculos dinâmicos, coletáveis e controle de velocidade progressiva.**

O jogador percorre uma estrada em movimento constante, desviando de obstáculos (como ônibus com variação de materiais), coletando itens e gerenciando o tempo restante sob velocidade crescente, com menus de início, pausa e créditos.

> [!IMPORTANT]
> **Parâmetros do projeto:**
> - **Engine:** Unity 6 (`6000.3.9f1`)
> - **Organização de Código:** Scripts divididos em `Management`, `Obstacles` e `Player` sob `Assets/Project/Scripts/`.

---

## Módulos e Funcionalidades

| Código | Módulo | Diretório | Escopo Resumido |
| :--- | :--- | :--- | :--- |
| **M01** | **Gerenciamento de Jogo & Fluxo** | `Assets/Project/Scripts/Management/` | Controle de velocidade (`GameSpeedController`), direção, movimento da pista (`RoadMovement`), cronômetro (`TempoRestante`), pausa, início e créditos. |
| **M02** | **Obstáculos & Coletáveis** | `Assets/Project/Scripts/Obstacles/` | Spawning dinâmico (`AddObstaclesV2`, `AddCollectables`), reciclagem/destruição fora de tela, detecção na pista, variação visual (`ChooseBusMaterial`) e feedback (`FeedbackManager`). |
| **M03** | **Controle do Jogador** | `Assets/Project/Scripts/Player/` | Movimentação responsiva entre faixas, física de desvio e colisões. |

---

## Stack Tecnológica

- **Engine & Linguagem:** **Unity 6 (`6000.3.9f1`) + C#**
- **Renderização & Assets:** **Low Poly PBR/Unlit Shaders, Skybox Cartoon e TextMeshPro**

---

## Como Executar

### Pré-requisitos
- **Unity Hub** com **Unity `6000.3.9f1`** (ou Unity 6 compatível).

### Passo a passo
1. Clone o repositório (`https://github.com/BrunoDanton/EndlessRunnerGame.git`).
2. Abra a pasta raiz pelo **Unity Hub** (**Add project from disk**).
3. Carregue a cena inicial em `Assets/` e execute no modo **Play**.

---

## Estrutura do Repositório

```text
EndlessRunnerGame/
├── Assets/
│   ├── Project/
│   │   └── Scripts/
│   │       ├── Management/  # Velocidade, pista, pausa, tempo, início e créditos
│   │       ├── Obstacles/   # Spawners de obstáculos/coletáveis e feedback
│   │       └── Player/      # Movimentação e controle do jogador
│   └── Asset Store/         # Pacotes visuais Low Poly, Skybox e GUI
├── Packages/                # Dependências Unity (UPM)
├── ProjectSettings/         # Configurações do projeto Unity
└── README.md                # Visão geral do projeto
```
