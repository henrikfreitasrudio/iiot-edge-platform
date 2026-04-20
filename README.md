# 🍓 IIoT Edge Platform (Raspberry Pi)

Plataforma completa de IIoT rodando em edge computing com Raspberry Pi, responsável por **coletar, processar, armazenar e disponibilizar dados de sensores em tempo real**.

## 🎯 Objetivo

Construir uma arquitetura real de IIoT com:

- Dispositivos embarcados (ESP32-C6)
- Comunicação assíncrona via MQTT
- Processamento desacoplado (worker)
- Banco otimizado para séries temporais (InfluxDB)
- API para consumo dos dados (FastAPI)

## 🧠 Arquitetura
```text
[ESP32-C6] → [MQTT Broker] → [Worker] → [InfluxDB] → [FastAPI] → [Dashboard]
```

## 🛠️ Tecnologias

### Edge
- Raspberry Pi Zero 2W
- Docker + Docker Compose

### Backend
- FastAPI (em desenvolvimento)
- Python

### Comunicação
- MQTT (Mosquitto)

### Processamento
- Worker assíncrono (Python + Paho MQTT)

### Banco de Dados
- InfluxDB (Time-Series Database)


## 📦 Serviços (Docker)

- **MQTT Broker** (Mosquitto)
- **Worker** (consome dados MQTT e salva no banco)
- **InfluxDB** (armazenamento de séries temporais)
- **Simulator** (simula ESP32 – fase atual)
- **API** (FastAPI – próxima etapa)

## ▶️ Subindo o ambiente

```bash
docker compose up --build
```

## 📡 Fluxo de dados (atual)
Simulator (ou ESP32 futuramente) gera dados
Publica via MQTT (iot/sensors)
Worker consome os dados
Worker processa e salva no InfluxDB
Dados ficam disponíveis para consulta
```

## 🧪 Exemplo de payload
```bash
{
  "device": "sim_esp32",
  "temperature": 25.3,
  "pressure": 70.1
}
```

## 📁 Estrutura do projeto

├── docker-compose.yml
├── .env
├── simulator/
│   ├── publisher.py
│   └── Dockerfile
├── worker/
│   ├── consumer.py
│   └── Dockerfile
├── api/               # (em desenvolvimento)
└── README.md


## 📊 Visualização de dados

Acesse o InfluxDB:

http://localhost:8086
Bucket: iot
Measurement: sensor_data


## 🚧 Próximas etapas
 Criar API com FastAPI
 Substituir simulator por ESP32 real (ESP-IDF)
 Criar endpoints de consulta (/sensors)
 Adicionar autenticação
 Dashboard (Grafana)


## 🔐 Segurança (planejado)
Token de acesso no InfluxDB
API Key por dispositivo
HTTPS (futuro)
MQTT com autenticação

## 🎯 Aplicações
Monitoramento industrial (IIoT)
Telemetria de sensores
Agricultura inteligente
Sistemas embarcados conectados

## 🧠 Conceitos aplicados
Arquitetura orientada a eventos
Edge computing
Processamento assíncrono
Time-series data
Sistemas distribuídos