# 🌐 Projeto IoT de Monitoramento e Otimização de Rotas GPS

Este documento apresenta três artefatos técnicos do projeto **IoT de Mobilidade Urbana**:  
1. Diagrama C4 (nível de sistema)  
2. Arquitetura detalhada (firmware + backend)  
3. Modelo de API REST/MQTT com exemplos JSON  

---

## 🧭 1. Diagrama C4 - Nível de Sistema

```mermaid
C4Context
    title Sistema de Otimização de Rotas GPS - Visão de Contexto

    Person(usuario, "Motorista/Usuário", "Utiliza o dispositivo IoT ou aplicativo móvel para receber rotas otimizadas.")
    System(sistema, "Sistema IoT de Otimização de Rotas", "Recebe dados de localização, processa e devolve sugestões de rotas.")
    System_Ext(api_maps, "API de Mapas e Tráfego", "Fornece informações externas de tráfego e rotas.")
    System_Ext(cloud_db, "Banco de Dados na Nuvem", "Armazena informações históricas de rotas e posições.")

    Rel(usuario, sistema, "Envia dados de localização / recebe rotas otimizadas", "MQTT/HTTP")
    Rel(sistema, api_maps, "Consulta condições de tráfego e rotas alternativas", "HTTP/JSON")
    Rel(sistema, cloud_db, "Armazena e consulta dados históricos", "SQL/NoSQL")
```

---

## ⚙️ 2. Arquitetura Detalhada

```mermaid
graph TD
    A["ESP32 ou Arduino IoT Device"] -->|GPS e Sensor de Velocidade| B["Coleta de Dados"]
    B --> C["Processamento Local"]
    C -->|MQTT Publish| D["Broker MQTT ou API REST"]
    D --> E["Servidor em Nuvem - Flask ou Spring Boot"]
    E --> F["Banco de Dados - PostgreSQL ou MongoDB"]
    E --> G["Serviço de Análise - Machine Learning"]
    G --> H["Motor de Roteamento Otimizado"]
    H -->|Rotas Otimizadas| A
    E --> I["Dashboard Web ou App Móvel"]
```

**Descrição das Camadas:**  
- **Dispositivo IoT:** coleta dados de GPS, velocidade e envia via MQTT/HTTP.  
- **Servidor na Nuvem:** processa dados recebidos, consulta API externa de mapas e aplica algoritmo de otimização.  
- **Banco de Dados:** armazena dados históricos e rotas.  
- **Camada de Visualização:** exibe rotas otimizadas e indicadores de desempenho.  

**Tratamento de Falhas:**  
- Buffer local no ESP32 para armazenar dados em caso de falha de rede.  
- Reconexão automática ao broker MQTT.  

**Segurança:**  
- Autenticação via token JWT.  
- Comunicação criptografada (TLS/SSL).  

---

## 🔌 3. Modelo de API REST e MQTT

### 🧱 API REST (HTTP)

**Endpoint:**  
`POST /api/v1/gps/data`  
**Descrição:** Recebe dados de localização do dispositivo IoT.

```json
{
  "device_id": "esp32-001",
  "timestamp": "2025-11-02T12:00:00Z",
  "latitude": -23.563210,
  "longitude": -46.654321,
  "speed": 45.2
}
```

**Resposta:**  
```json
{
  "status": "received",
  "next_route": {
    "destination": "Rua A, 1200",
    "estimated_time": "12 min",
    "route_points": [[-23.5621, -46.6531], [-23.5630, -46.6540]]
  }
}
```

### 📡 MQTT Topics

| Topic | Payload (JSON) | Descrição |
|-------|----------------|-----------|
| `iot/gps/<device_id>/data` | `{ "lat": -23.563, "lon": -46.654, "speed": 45 }` | Publicação dos dados de GPS |
| `iot/gps/<device_id>/route` | `{ "route_id": 102, "points": [...] }` | Retorno de rota otimizada |
| `iot/gps/<device_id>/status` | `{ "battery": 90, "signal": "strong" }` | Status do dispositivo |

---

**Observação:**  
Todos os dados devem ser transmitidos de forma segura utilizando **TLS (porta 8883)** para MQTT e **HTTPS (porta 443)** para REST.
