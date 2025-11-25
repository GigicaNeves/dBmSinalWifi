# Documentação — Monitoramento de Potência do Sinal Wi-Fi

## Sumário

<details>
  <summary><a href="#c1">1. Introdução</a></summary>
</details>

<details>
  <summary><a href="#c2">2. Objetivo</a></summary>
</details>

<details>
  <summary><a href="#c3">3. Desenvolvimento</a></summary>
  <ul>
    <li><a href="#c3.1">3.1. Montagem Física</a></li>
    <li><a href="#c3.2">3.2. Medição do Sinal Wi-Fi (RSSI em dBm)</a></li>
    <li><a href="#c3.3">3.3. Envio dos Dados via MQTT</a></li>
    <li><a href="#c3.4">3.4. Configuração da Dashboard Online</a></li>
    <li><a href="#c3.5">3.5. Testes Experimentais</a></li>
  </ul>
</details>

<details>
  <summary><a href="#c4">4. Resultados</a></summary>
</details>

<details>
  <summary><a href="#c5">5. Conclusão</a></summary>
</details>

---

# <a name="c1"></a>1. Introdução

&nbsp; A conectividade sem fio é um dos pilares da Internet das Coisas (IoT), especialmente em ambientes onde a transmissão de dados depende da estabilidade do sinal Wi-Fi. A intensidade desse sinal, medida em dBm (decibel-milliwatt), influencia diretamente na qualidade da comunicação entre dispositivos IoT e plataformas em nuvem.

&nbsp; Visando aplicar conceitos de tecnologia embarcada, comunicação MQTT e análise de radiofrequência, este projeto propõe a implementação de um **sistema IoT capaz de monitorar o nível de sinal Wi-Fi utilizando um ESP32**, enviando os valores coletados para uma **dashboard online**, onde podem ser acompanhados em tempo real.

&nbsp; Além da coleta e transmissão de dados, o projeto realiza **testes em ambientes controlados**, incluindo a utilização do **elevador do Inteli como simulação de gaiola de Faraday**, para analisar o comportamento do sinal em condições de bloqueio eletromagnético.

---

# <a name="c2"></a>2. Objetivo

&nbsp; O objetivo do projeto é desenvolver um sistema IoT funcional para **monitorar a variação da intensidade do sinal Wi-Fi**, com transmissão via MQTT e visualização em tempo real em uma plataforma online.

**Objetivos específicos:**

- Medir continuamente o sinal Wi-Fi (RSSI) em dBm utilizando o ESP32
- Exibir os valores capturados via porta serial
- Enviar os dados para uma plataforma online via MQTT
- Configurar um gráfico contínuo para visualização em tempo real (tempo × dBm)
- Realizar testes em diferentes ambientes, observando variações do sinal
- Simular bloqueio por gaiola de Faraday no elevador e registrar os resultados
- Documentar o experimento com vídeo demonstrativo

---

# <a name="c3"></a>3. Desenvolvimento

## <a name="c3.1"></a>3.1. Montagem Física

<div align="center">
<sub>Figura 1 – Montagem do protótipo com ESP32</sub>  
<img src="../assets/montagem_esp.jpg" width="100%">  
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

### Componentes utilizados

| Componente            | Quantidade | Função                                   |
| --------------------- | ---------- | ---------------------------------------- |
| ESP32                 | 1          | Medição de sinal e envio MQTT            |
| Cabo USB              | 1          | Alimentação e comunicação com IDE        |
| Antena                | 1          | Transmissão e recepção de sinais sem fio |
| Protoboard (opcional) | 1          | Organização dos pinos                    |
| Notebook + IDE        | 1          | Execução e monitoramento do código       |

---

## <a name="c3.2"></a>3.2. Medição do Sinal Wi-Fi (RSSI em dBm)

&nbsp; O ESP32 permite a leitura do nível de sinal da rede Wi-Fi à qual está conectado utilizando a função **WiFi.RSSI()**, retornando um valor negativo em dBm (quanto mais próximo de 0, melhor a qualidade).

Trecho do código:

```cpp
int32_t dBm = WiFi.RSSI();
Serial.printf("Nível de Sinal Wi-Fi: %d dBm\n", dBm);
```

- Valores típicos:

  - **-30 dBm:** Excelente sinal (próximo ao roteador)
  - **-70 dBm:** Sinal aceitável
  - **-90 dBm ou abaixo:** Sinal crítico

---

## <a name="c3.3"></a>3.3. Envio dos Dados via MQTT

&nbsp; Foi utilizada a biblioteca **UbidotsEsp32Mqtt.h**, que facilita a autenticação e a publicação de variáveis na plataforma Ubidots.

Trecho principal do código:

```cpp
#include "UbidotsEsp32Mqtt.h"

const char *WIFI_SSID = "Inteli.Iot";
const char *WIFI_PASS = "%(Yk(sxGMtvFEs.3";
const char *UBIDOTS_TOKEN = "seu token";
const char *DEVICE_LABEL = "esp32_t17_seugrupo";
const char *VARIABLE_LABEL = "dbm";
const char *CLIENT_ID = "seu_id";

void loop() {
  if (WiFi.status() == WL_CONNECTED) {
    int32_t dBm = WiFi.RSSI();
    if (millis() - last_publish > PUBLISH_INTERVAL) {
      ubidots.add(VARIABLE_LABEL, dBm);
      ubidots.publish(DEVICE_LABEL);
      Serial.printf("Nível de Sinal Wi-Fi: %d dBm\n", dBm);
    }
  }
}
```

---

## <a name="c3.4"></a>3.4. Configuração da Dashboard Online

&nbsp; Na plataforma Ubidots, foi criada uma dashboard com:

- **Gráfico contínuo (tempo × dBm)**
- Indicadores numéricos
- Histórico de valores
- Status de conexão do dispositivo

Variável configurada:

| Variável | Descrição                                    |
| -------- | -------------------------------------------- |
| `dbm`    | Intensidade do sinal Wi-Fi medida pelo ESP32 |

---

## <a name="c3.5"></a>3.5. Testes Experimentais

<div align="center">
<sub>Figura 2 – Simulação de variação de sinal em diferentes ambientes</sub><br>
<img src="../assets/teste_ambientes.jpg" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

&nbsp; Os testes foram conduzidos de forma itinerante, com deslocamento por diferentes locais da instituição, com o objetivo de identificar oscilações na intensidade do sinal Wi-Fi conforme a distância e a presença de barreiras físicas ou estruturais. A coleta foi realizada em tempo real, sendo monitorada através do dashboard online.

### **Etapas de Teste**

1. **Sala de aula (nível térreo)** – Monitoramento inicial por **10 segundos** em ambiente controlado
2. **Catraca da recepção (próximo à bancada dos recepcionistas)** – Monitoramento por **10 segundos**
3. **Posto do IT Bar (1º andar)** – Monitoramento por **10 segundos**
4. **Interior do elevador (porta fechada)** – Simulação de _gaiola de Faraday_ por **20 segundos**
5. **Laboratório do André Leal (2º andar)** – Monitoramento por **10 segundos**
6. **Final do mezanino 2 (última sala de reunião)** – Monitoramento por **10 segundos**
7. **Descida pelo elevador (sem permanecer dentro)** – Apenas transição (sem pausa de coleta)
8. **Área externa (fora do Inteli, após atravessar a rua)** – Monitoramento final por **10 segundos**
9. **Encerramento da gravação** imediatamente após o último ponto de teste

📹 _Toda a experiência foi registrada em vídeo, com duração aproximada de 3 minutos, evidenciando simultaneamente as leituras do ESP32 na dashboard e o deslocamento físico entre os ambientes._

[Link de Acesso ao Vídeo](https://drive.google.com/file/d/1EZX1jd0__QW-uuGpwvVkhAsRtyT2AcE8/view?usp=drivesdk)

---

# <a name="c4"></a>4. Resultados

&nbsp; A avaliação das leituras em tempo real identificou padrões consistentes com o comportamento esperado do sinal Wi-Fi em diferentes condições de propagação:

- Ambientes abertos e próximos ao roteador apresentaram maior estabilidade
- Locais com barreiras físicas (andares superiores e corredores afastados) apresentaram leve atenuação
- O interior do elevador, simulando efeito de gaiola de Faraday, resultou em queda expressiva de sinal
- Após a saída do elevador e em ambiente externo, houve rápida recuperação da potência do sinal

Abaixo é possível ver as variações dentro do intervalo definido:

<div align="center">
<sub>Figura 3 – Variação de sinal na sala de aula</sub><br>
<img src="../assets/sala_de_aula.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 4 – Variação de sinal na recepção</sub><br>
<img src="../assets/recepcao.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 5 – Variação de sinal no IT bar</sub><br>
<img src="../assets/it_bar.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 6 – Variação de sinal no elevador</sub><br>
<img src="../assets/elevador.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 7 – Variação de sinal no Lab</sub><br>
<img src="../assets/laboratorio.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 8 – Variação de sinal na sala final (mezanino 2)</sub><br>
<img src="../assets/sala_de_reuniao.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

<div align="center">
<sub>Figura 9 – Variação de sinal na área externa</sub><br>
<img src="../assets/area_externa.png" width="100%"><br>
<sup>Fonte: Material produzido pelos autores (2025)</sup>
</div>

### **Resumo das medições observadas (valores aproximados)**

| Local do teste               | Tempo de coleta | Média (dBm)            | Observações                               |
| ---------------------------- | --------------- | ---------------------- | ----------------------------------------- |
| Sala de aula                 | 10s             | **-56,6**              | Ambiente estável                          |
| Recepção                     | 10s             | **-60**                | Pequena interferência de fluxo de pessoas |
| IT Bar (1º andar)            | 10s             | **-58,2**              | Distância relativa do roteador            |
| **Elevador (porta fechada)** | **20s**         | **-76,6**              | Simulação de gaiola de Faraday (bloqueio) |
| **Momento pós-elevador**     | —               | **Retorno para ~ -66** | Confirmada normalização dos níveis        |
| Lab. André Leal              | 10s             | **-44,6**              | Maior proximidade do roteador             |
| Sala final (mezanino 2)      | 10s             | **-47**                | Mesmo andar do roteador                   |
| Descendo elevador            | —               | —                      | Apenas transição                          |
| _Área externa_               | 10s             | **-73,6**              | Recuperação rápida do sinal               |

# <a name="c5"></a>5. Conclusão

&nbsp; O projeto demonstrou que é possível utilizar o ESP32 como ferramenta eficiente de **monitoramento da qualidade de conexão Wi-Fi**, com transmissão em tempo real via MQTT para plataformas IoT.

&nbsp; A simulação de ambientes restritos, como o elevador, reforçou a influência da interferência eletromagnética sobre o sinal. O experimento evidenciou a importância do monitoramento contínuo em ambientes críticos para aplicações IoT.

&nbsp; Além disso, o desenvolvimento proporcionou aprendizado prático sobre **protocolos IoT, componentes embarcados e análise de dados de conectividade**, conteúdos diretamente aplicáveis em soluções reais de tecnologia e automação.
