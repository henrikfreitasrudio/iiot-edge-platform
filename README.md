# 🍓 IIoT Edge Platform (Raspberry Pi)

Sistema completo de IIoT rodando em edge computing com Raspberry Pi, responsável por coletar, processar e disponibilizar dados enviados por dispositivos ESP32.

## 🎯 Objetivo

Criar uma plataforma real de IIoT com:

* Dispositivos embarcados enviando dados
* Raspberry Pi como gateway local
* Backend containerizado
* Armazenamento e visualização

## 🧠 Arquitetura

```
ESP32 (sensor)
     ↓ Wi-Fi
Raspberry Pi (Docker)
     ↓
FastAPI Backend
     ↓
Banco de Dados
```

## 🛠️ Tecnologias

* Raspberry Pi Zero 2W
* Docker + Docker Compose
* FastAPI
* PostgreSQL
* MQTT (futuro)
* Nginx (futuro)

## 📦 Serviços (Docker)

* API (FastAPI)
* Banco de dados
* (Futuro) Broker MQTT
* (Futuro) Grafana

## ▶️ Subindo o ambiente

```bash
docker-compose up -d
```

## 🌐 Endpoints

* `POST /sensor-data` → Recebe dados do ESP32
* `GET /sensor-data` → Consulta dados

## 📡 Exemplo de fluxo

1. ESP32 lê sensor
2. Envia via HTTP para Raspberry Pi
3. API processa e salva
4. Dados disponíveis via API

## 📁 Estrutura

```
.
├── docker-compose.yml
├── backend/
│   ├── app/
│   └── Dockerfile
```

## 🔐 Segurança (planejado)

* JWT Authentication
* API Key por dispositivo
* HTTPS

## 🔮 Roadmap

* [ ] Integração MQTT
* [ ] Dashboard com Grafana
* [ ] Sistema de alertas
* [ ] OTA para ESP32
* [ ] Edge AI (visão computacional)

## 🎯 Aplicações

* Monitoramento industrial
* Agricultura inteligente
* Automação residencial
* Sistemas embarcados distribuídos

---
