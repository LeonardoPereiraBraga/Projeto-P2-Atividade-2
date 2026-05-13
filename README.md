# 🎬 Android Tube - Player de Vídeo Customizado

# Autor

Nome: Leonardo Pereira Braga

## 📌 Descrição do Projeto

Este projeto consiste no desenvolvimento de um reprodutor de vídeo nativo para **Android** utilizando **Java**. O diferencial desta aplicação é a implementação de controles customizados, indo além do player padrão do sistema, permitindo uma experiência de usuário mais personalizada.

A aplicação foca na manipulação de mídia local e no controle dinâmico de interface, abordando conceitos como:

- Ciclo de vida da mídia no **VideoView**
- Controle de fluxo com **Handlers** e **Runnables**
- Manipulação dinâmica de recursos (Troca de vídeos em tempo real)
- Sincronização de interface (SeekBar e Timer)
- Estilização de componentes nativos via **XML**

---

## 🚀 Funcionalidades

### 📺 Player de Vídeo Interativo

- Reprodução de múltiplos arquivos de vídeo armazenados localmente (`res/raw`).
- Interface escura (Dark Mode) para melhor foco no conteúdo visual.

### 🔘 Seletor de Conteúdo

- Três botões dedicados que permitem ao usuário alternar entre diferentes vídeos sem fechar o app ou reiniciar a Activity.
- Carregamento dinâmico de URI baseado na escolha do usuário.

### ⏱️ Controle de Reprodução

- **SeekBar Funcional:** Permite que o usuário arraste para qualquer ponto do vídeo (seekTo).
- **Timer Dinâmico:** Exibição do tempo atual e duração total formatados em `mm:ss`.
- **Play/Pause Customizados:** Botões de ação rápida para controlar o estado da mídia.

### 🔄 Sincronização Automática

- Uso de um `Handler` para atualizar a posição da barra de progresso a cada segundo, garantindo que a interface reflita o estado real do vídeo.

---

## 🛠️ Tecnologias Utilizadas

- **Java** (Lógica de programação)
- **Android Studio** (IDE)
- **XML Layouts** (Design responsivo com LinearLayout e ImageView)
- **MediaPlayer & VideoView API** (Mecanismo de vídeo)
- **Vector Assets** (Ícones de controle)

---

## 🎯 Objetivo Educacional

Este projeto foi desenvolvido com o objetivo de:

- Dominar a integração de recursos de mídia em apps Android.
- Entender o funcionamento de Threads secundárias para atualização de UI (Runnable).
- Praticar a formatação de dados temporais e manipulação de objetos URI.
- Implementar lógica de troca de contexto de hardware de forma eficiente.

## 👨‍💻 Autor

Projeto desenvolvido para fins educacionais e prática de desenvolvimento mobile.

---

## 📄 Licença

Este projeto é de uso livre para fins acadêmicos.
