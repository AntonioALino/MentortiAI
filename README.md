<p align="center">
  <img src="https://img.shields.io/badge/Electron-191970?style=for-the-badge&logo=Electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Ollama-White?style=for-the-badge&logo=ollama&logoColor=black" alt="Ollama" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge" alt="PRs Welcome" />
</p>

# MentortiAI

A maioria das ferramentas de entrevista com IA ajuda você a trapacear.

O MentoriAI ajuda você a realmente se sair melhor.

> **O seu treinador de entrevistas definitivo: feedback técnico e comportamental guiado por IA local, sem trapaças em tempo real.**

O **MentortiAI** é uma aplicação desktop open-source construída com Electron. Ele grava silenciosamente o áudio e a tela das suas entrevistas de TI, transcreve a conversa e utiliza modelos avançados de IA de texto e visão para fornecer um feedback **estritamente pós-entrevista**.

Descubra seus gaps técnicos e entenda a imagem que a sua linguagem corporal está transmitindo, tudo isso processado de forma **100% privada na sua própria máquina**.

---

# 💡 A Regra de Ouro (Crescimento > Trapaça)

O mercado está saturado de extensões que prometem "soprar" respostas durante a call. Nós acreditamos que isso destrói a confiança do processo seletivo e sabota o crescimento real do profissional.

O **MentortiAI** bloqueia qualquer feedback durante a entrevista. A interface principal é minimizada, atuando como um simulador de postura executiva e um Tech Recruiter Sênior silencioso.

O relatório completo com a análise só é gerado e entregue quando você clica em **"Finalizar Entrevista"**.

---

# ✨ Principais Funcionalidades

### 🎧 Captura Nativa (Áudio e Tela)

Utilização da API `desktopCapturer` do Electron para gravar de forma simplificada:

- Microfone
- Áudio do recrutador
- Miniatura da webcam no software de videoconferência

---

### 👁️ Análise Comportamental (Visão)

Extração inteligente de frames do vídeo gravado (**low-FPS**).  
Os frames alimentam o modelo **LLaVA** para avaliar:

- contato visual
- postura
- tensão
- comunicação não-verbal

---

### 📝 Transcrição Local

Integração com **Whisper** (via chamadas nativas do Node.js) para transcrever a conversa **offline com alta precisão**.

---

### 🧠 Feedback Técnico Pós-Entrevista

Integração fluida com **Ollama** para rodar LLMs locais (ex: Llama 3).

A IA cruza:

- perguntas do recrutador
- suas respostas

E gera **sugestões objetivas de melhoria**.

---

### 🔒 Privacidade Total

Seus dados sensíveis de entrevista **nunca saem do seu computador**.

Todo o processamento roda **localmente**.

---

# 🏗️ Arquitetura e Stack

**Frontend / UI**

- React
- TypeScript
- TailwindCSS

**Backend / Processo Principal**

- Electron
- Node.js
- Sistema de arquivos
- Gravação de mídia
- Execução de subprocessos

**IA (Texto & Visão)**

- Whisper → Transcrição
- Ollama API
  - Llama 3 → análise técnica
  - LLaVA → análise de imagem

---

# 🚀 Como Rodar Localmente

## Pré-requisitos

1. Instalar **Node.js (v18+)**
2. Instalar **Ollama**

https://ollama.com/

3. Baixar os modelos no terminal:

```bash
ollama run llama3
ollama run llava
```

## Instalação

```bash

# Clone o repositório
git clone https://github.com/seu-usuario/mentortiai.git

# Entre na pasta do projeto
cd mentortiai

# Instale as dependências
npm install

# Inicie o app em modo de desenvolvimento
npm start
```

# Features futuras -> Sinta-se livra para contribuir 

Este é um projeto vibe-coded construído pela comunidade de devs para devs.

Precisamos de ajuda principalmente nas áreas:

⚙️ Otimização do desktopCapturer

Melhorar a eficiência da gravação de tela no Electron para reduzir impacto na CPU durante entrevistas.

---

🎬 Processamento de Mídia em Node.js

Integrar FFmpeg para extrair frames do vídeo.

Exemplo:

1 frame a cada 10 segundos

enviado para análise no LLaVA

---

🧠 Engenharia de Prompt

Refinar a orquestração entre:

feedback comportamental do LLaVA

feedback técnico do Llama 3

Para gerar um relatório único e coerente.

---

📄 Licença

Distribuído sob a licença MIT.

Veja o arquivo LICENSE para mais informações.



