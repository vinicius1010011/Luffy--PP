# 🏴‍☠️ Luffy PP — Padrões de Projeto na Prática

Aplicação web de página única (SPA) interativa inspirada em **One Piece**, onde o usuário gerencia os status, transformações (*Gears*) e equipamentos de **Monkey D. Luffy**. 

O projeto foi desenvolvido como trabalho prático da disciplina de **Padrões de Projeto**, utilizando **JavaScript puro (ES Modules)** sem frameworks para manter a implementação dos padrões explícita e desacoplada.

🔗 **Acesse o projeto rodando:** https://github.com/vinicius1010011/Luffy--PP

---

## 🏛️ Arquitetura e Padrões Implementados

O fluxo da aplicação segue o pipeline: `UI (HTML) ➔ Facade ➔ Command ➔ Luffy (State / Strategy / Decorator) ➔ Observer ➔ Factory`.

| Padrão | Implementação no Projeto | Responsabilidade |
| :--- | :--- | :--- |
| **Singleton** | `Luffy` | Garante que exista apenas uma instância do personagem principal em toda a aplicação. |
| **Dependency Injection** | Inicialização do núcleo | Injeta explicitamente serviços externos (áudio, notificadores e configurações) sem acoplamento rígido. |
| **Facade** | `PirateSystemFacade` | Centraliza toda a comunicação entre a interface e as regras de negócio. Os botões nunca acessam o domínio diretamente. |
| **Command** | `EatMeatCommand`, `SwitchGearCommand`, etc. | Encapsula cada ação do usuário como um objeto independente, alimentando o histórico de ações na tela. |
| **Strategy** | `BaseGearStrategy`, `GearSecondStrategy`, `GearFifthStrategy` | Alterna em tempo de execução as regras matemáticas de consumo de energia e ganho de poder. |
| **State** | `EnergizedState`, `HungryState`, `ExhaustedOldState`, `KnockedOutState` | Controla o ciclo de vida automático do personagem e restringe ações conforme sua condição atual. |
| **Decorator** | `StrawHatDecorator`, `CaptainCoatDecorator`, `ConquerorHakiDecorator` | Adiciona bônus de atributos e camadas visuais ao avatar SVG dinamicamente, sem alterar a classe base. |
| **Observer** | `LuffyEventSubject` / `AudioObserver` / `UIObserver` | Reage automaticamente às mudanças de estado e níveis críticos, disparando alertas visuais e sonoros. |
| **Factory** | `SoundEffectFactory` | Centraliza a geração de efeitos sonoros sintetizados via Web Audio API conforme o evento disparado. |

---

## 📂 Estrutura de Diretórios

```text
├── assets/
│   └── css/            # Estilização e animações do avatar modular
├── src/
│   ├── core/           # Núcleo de domínio e configurações base
│   ├── patterns/
│   │   ├── command/    # Classes de comandos e histórico
│   │   ├── decorator/  # Equipamentos e buffs visuais/numéricos
│   │   ├── di/         # Contêiner/injeção de dependências
│   │   ├── facade/     # Fachada de comunicação com a UI
│   │   ├── factory/    # Fábrica de efeitos sonoros
│   │   ├── observer/   # Publicadores e assinantes de eventos
│   │   ├── singleton/  # Controle de instância única
│   │   ├── state/      # Estados do ciclo de vida do personagem
│   │   └── strategy/   # Estratégias de combate e metabolismo (Gears)
│   └── main.js         # Ponto de entrada e amarração da aplicação
└── index.html          # Interface da SPA
