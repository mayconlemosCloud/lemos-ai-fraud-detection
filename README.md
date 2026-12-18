<div align="center">

# 🛡️ Lemos AI · Fraud Detection

**Cada fatura passa por agentes independentes e por uma IA antifraude, com o resultado na tela em tempo real.**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_AI-4285F4?style=for-the-badge&logo=google-gemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)

</div>

---

## 📺 Demonstração

![Demonstração do Sistema](./demo.webp)

## 💡 O que mostra

- 🤖 **IA como etapa de um fluxo**, não como chat: o Gemini recebe a fatura, decide e o sistema segue
- 📨 **Arquitetura orientada a eventos**: nenhum serviço chama o outro direto, tudo passa pelo Kafka
- ⚡ **Tempo real ponta a ponta**: do clique até o veredito da IA, o front acompanha cada etapa via WebSocket
- 🧩 **Agentes desacoplados**: dá para trocar o modelo de IA ou o banco sem tocar nos outros serviços

## 📐 Arquitetura

```mermaid
graph LR
    A[🖥️ Frontend<br/>Nginx] -->|1. POST| B(Producer API<br/>& WS Gateway)
    B -->|2. Criada| K{Kafka}
    K -->|3. Consume| C(🏦 Bank Agent<br/>Persistência)
    C -->|4. Save| S[(SQLite)]
    C -->|5. Salva| K
    K -->|6. Consume| D(🤖 AI Agent<br/>Gemini)
    D -->|7. Análise| G((Google AI))
    D -->|8. Update| S
    D -->|9. Finalizado| K
    K -->|10. Bridge| B
    B -->|11. Push| A
```

| Serviço | Papel |
|---|---|
| `invoice-producer` | 🚪 Porta de entrada e ponte WebSocket (Socket.io) com o front |
| `invoice-consumer` | 🏦 Agente bancário: persiste as faturas |
| `invoice-updater` | 🤖 Agente de IA: analisa fraude com Gemini e fecha o status |
| `invoice-frontend` | 🖥️ Acompanha todo o processo visualmente |

## 🚀 Rodar

```bash
# 1. coloque sua GEMINI_API_KEY no .env
docker-compose up --build
```

Acesse **http://localhost:8080**.

> 🔐 Chaves só por variável de ambiente: nunca no código nem nas imagens Docker.

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>
