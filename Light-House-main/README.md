# 💡 LightHouse — Controle de Ambientes

Sistema web para controle de iluminação de ambientes, desenvolvido com **Spring Boot** (back-end) e **Thymeleaf + HTML/CSS/JS** (front-end).

---

## 📋 Sobre o Projeto

O **LightHouse** é uma aplicação de automação residencial simples que permite ligar e desligar as luzes de diferentes cômodos de uma casa. Por meio de uma interface web intuitiva, o usuário pode controlar cada ambiente individualmente ou acionar todos de uma vez.

---

## 🚀 Funcionalidades

- Listar todos os ambientes cadastrados
- Ligar/desligar a luz de um ambiente individualmente (toggle)
- Ligar todas as luzes de uma vez
- Apagar todas as luzes de uma vez
- Painel de estatísticas em tempo real (ambientes iluminados, apagados e total)
- Notificações visuais (toast) para feedback de ações

---

## 🛠️ Tecnologias Utilizadas

### Back-end
- **Java 17+**
- **Spring Boot**
- **Spring Data JPA**
- **Hibernate**
- **Springdoc OpenAPI (Swagger)**
- **Banco de dados relacional** (ex.: H2, MySQL ou PostgreSQL)

### Front-end
- **Thymeleaf** (template engine)
- **HTML5 / CSS3 / JavaScript**
- Fontes: [Rajdhani](https://fonts.google.com/specimen/Rajdhani) e [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)

---

## 📁 Estrutura do Projeto

```
src/
└── main/
    ├── java/
    │   └── luzes/coresystemstgr/
    │       └── quartos/
    │           ├── Quartos.java          # Entidade JPA
    │           ├── QuartosRepository.java
    │           ├── QuartosService.java
    │           └── QuartosController.java
    └── resources/
        ├── templates/
        │   └── index.html               # Interface principal (Thymeleaf)
        ├── static/
        │   └── style.css
        └── application.properties
```

---

## ⚙️ Como Executar

### Pré-requisitos

- Java 17 ou superior
- Maven 3.8+

### Passos

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/lighthouse.git
cd lighthouse

# 2. Execute a aplicação
./mvnw spring-boot:run

# 3. Acesse no navegador
http://localhost:8080
```

---

## 🔌 Endpoints da API

Base URL: `http://localhost:8080/api/quartos`

| Método | Rota                        | Descrição                              |
|--------|-----------------------------|----------------------------------------|
| GET    | `/api/quartos`              | Retorna todos os ambientes             |
| POST   | `/api/quartos`              | Cadastra um novo ambiente              |
| POST   | `/api/quartos/{id}/toggle`  | Alterna o estado da luz do ambiente    |
| POST   | `/api/quartos/all/on`       | Liga todas as luzes                    |
| POST   | `/api/quartos/all/off`      | Apaga todas as luzes                   |

### Exemplo de resposta — `GET /api/quartos`

```json
{
  "rooms": [
    {
      "room": "Sala",
      "light": "on",
      "status": "iluminado"
    },
    {
      "room": "Cozinha",
      "light": "off",
      "status": "apagado"
    }
  ]
}
```

### Documentação interativa (Swagger)

Após subir a aplicação, acesse:

```
http://localhost:8080/swagger-ui.html
```

---

## 🗄️ Modelo de Dados

### Entidade `Quartos`

| Campo    | Tipo    | Descrição                          |
|----------|---------|------------------------------------|
| `id`     | Long    | Identificador único (gerado automaticamente, oculto na API) |
| `room`   | String  | Nome do ambiente (ex.: "Sala")     |
| `light`  | String  | Estado da luz: `"on"` ou `"off"`   |
| `status` | String  | Descrição do estado: `"iluminado"` ou `"apagado"` |

---

## 🖥️ Interface

A interface conta com:

- **Header** com logo, badge de status do sistema e botões de ação global
- **Painel de estatísticas** com contadores de ambientes iluminados, apagados e total
- **Grade de cards** com cada ambiente cadastrado, exibindo ícone, nome, status e toggle interativo
- **Notificações toast** para feedback de ações bem-sucedidas ou erros

---

## 🤖 Firmware ESP32 (Arduino)

O projeto conta também com um cliente físico rodando em um **ESP32**, que consome a API REST e controla LEDs reais conectados aos pinos GPIO.

### Bibliotecas necessárias

Instale via **Library Manager** na Arduino IDE:

- `WiFi` (nativa do ESP32)
- `HTTPClient` (nativa do ESP32)
- `ArduinoJson` (Benoit Blanchon)

### Mapeamento de pinos

| Ambiente | Pino GPIO |
|----------|-----------|
| Cozinha  | 2         |
| Quarto   | 4         |
| Sala     | 5         |

### Código

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "SEU_SSID";
const char* password = "SUA_SENHA";

#define LED_COZINHA 2
#define LED_QUARTO  4
#define LED_SALA    5

void setup() {
  Serial.begin(9600);

  pinMode(LED_COZINHA, OUTPUT);
  pinMode(LED_QUARTO, OUTPUT);
  pinMode(LED_SALA, OUTPUT);

  WiFi.begin(ssid, password);
  Serial.print("Conectando");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi conectado!");
}

void loop() {
  HTTPClient http;
  http.begin("http://SEU_IP:8080/api/quartos");

  int httpCode = http.GET();

  if (httpCode == HTTP_CODE_OK) {
    String payload = http.getString();
    Serial.println(payload);

    DynamicJsonDocument documento(2048);
    DeserializationError error = deserializeJson(documento, payload);

    if (!error) {
      JsonArray rooms = documento["rooms"];

      for (JsonObject room : rooms) {
        String nome   = room["room"].as<String>();
        bool   ligado = String(room["light"].as<String>()) == "on";

        int pin = -1;
        if      (nome == "cozinha") pin = LED_COZINHA;
        else if (nome == "quarto")  pin = LED_QUARTO;
        else if (nome == "sala")    pin = LED_SALA;

        if (pin != -1) {
          digitalWrite(pin, ligado ? HIGH : LOW);
          Serial.printf("  %s -> %s\n", nome.c_str(), ligado ? "ON" : "OFF");
        }
      }

    } else {
      Serial.println("Erro ao fazer parse do JSON");
    }

  } else {
    Serial.printf("Erro HTTP: %d\n", httpCode);
  }

  http.end();
  delay(300);
}
```

### Como funciona

1. O ESP32 conecta-se à rede Wi-Fi configurada em `ssid` e `password`.
2. A cada **300 ms**, realiza um `GET /api/quartos` para buscar o estado atual dos ambientes.
3. Para cada cômodo retornado, verifica o campo `light` e aciona o pino GPIO correspondente com `HIGH` (ligado) ou `LOW` (apagado).
4. O estado dos LEDs físicos fica sempre sincronizado com a interface web.

> ⚠️ Substitua `SEU_SSID`, `SUA_SENHA` e `SEU_IP` pelas credenciais da sua rede e pelo IP da máquina que executa a API. Certifique-se de que o ESP32 e o servidor Spring Boot estão na **mesma rede local**.

---

## 📄 Licença

Este projeto está sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

> Desenvolvido com ☕ Java e ⚡ ESP32 por **Luma K. de Siqueira** e **Tales G. Rodolfo**.