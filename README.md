# Inteli – Instituto de Tecnologia e Liderança

<p align="center">
<a href="https://www.inteli.edu.br/">
<img src="./assets/inteli.png" alt="Inteli - Instituto de Tecnologia e Liderança" width="40%">
</a>
</p>

# Monitoramento de Potência do Sinal Wi-Fi com ESP32

## 👨‍🎓 Integrantes

- <a href="https://www.linkedin.com/in/giovanna-neves-rodrigues/">Giovanna Neves</a>
- <a href="https://www.linkedin.com/in/isabel-montenegro01/">Isabel Montenegro</a>

## 👩‍🏫 Professora

- <a href="https://www.linkedin.com/in/crishna-irion-7b5aa311/">Crishna Irion</a>

---

## 📜 Sobre o Projeto

&nbsp; O projeto consiste no desenvolvimento de um sistema IoT para **monitoramento da intensidade do sinal Wi-Fi (em dBm)** utilizando um **ESP32**, enviando os valores coletados em **tempo real para uma plataforma online via protocolo MQTT**.

O sistema implementado é capaz de:

- Conectar o ESP32 a uma rede Wi-Fi
- Medir continuamente o nível de sinal Wi-Fi (RSSI) em dBm
- Exibir os valores medidos via porta serial (Arduino IDE)
- Publicar os dados via MQTT para uma plataforma online
- Visualizar a evolução desses valores em um **dashboard com gráfico contínuo (tempo × dBm)**

&nbsp; O projeto aborda conceitos de **IoT, redes Wi-Fi, radiofrequência, comunicação MQTT e análise de dados em tempo real**, demonstrando uma solução prática de monitoramento de qualidade de sinal em ambientes internos.

---

## 🔬 Procedimentos de Teste

&nbsp; Para avaliar o comportamento do sistema, foram realizados os seguintes testes experimentais:

- Coleta de dados em diferentes ambientes (sala de aula, corredor, área aberta)
- Deslocamento do dispositivo até o **elevador do Inteli**, simulando uma _gaiola de Faraday_, para observar:

  - A queda do sinal durante o tempo dentro do elevador
  - A recuperação do sinal após sair (após no mínimo 5 segundos)

- Análise da evolução dos valores no dashboard em tempo real

📹 Toda a experiência foi registrada em vídeo, evidenciando o funcionamento da solução durante os testes.

---

## 📁 Estrutura de Pastas

- **assets/**
  Imagens, vídeos, diagramas e registros visuais dos testes.

- **codigos/**
  Arquivos de firmware para o ESP32 (medição e envio MQTT).

- **document/**
  Documentação técnica e relatórios do projeto.

- **README.md**
  Documento principal de apresentação do projeto.

---

## 📡 Funcionalidades

- Monitoramento contínuo da potência do sinal Wi-Fi (RSSI)
- Conexão Wi-Fi automatizada com reconexão
- Publicação dos dados via MQTT
- Dashboard com gráfico em tempo real (tempo × dBm)

### Funcionalidades que serão detalhadas no `documentacao.md`

- Configuração e autenticação MQTT
- Lógica de coleta e intervalo de amostragem
- Parametrização do tempo de teste
- Layout e estrutura do dashboard
- Análise comparativa dos ambientes monitorados

---

## 🛠️ Tecnologias Utilizadas

- **ESP32**
- **MQTT (plataforma online)**
- **C/C++ (Arduino Framework)**
- **Arduino IDE**
- **Placa de prototipagem / protoboard**
- **Dashboard online com suporte a gráfico contínuo**
- **Serial Monitor**

---

## 📌 Como Executar

1. Instale o **Arduino IDE** ou **PlatformIO**

2. Instale a biblioteca necessária:

   ```
   UbidotsEsp32Mqtt.h
   ```

3. Configure no código o acesso:

   - Nome e senha do Wi-Fi
   - Host e porta MQTT
   - Token de autenticação da plataforma

4. Faça upload do código:

   ```
   /codigos/monitoramento_wifi.ino
   ```

5. Abra o **Serial Monitor** para verificar os valores em dBm

6. Acesse a **dashboard online** para visualizar o gráfico da coleta em tempo real

---

## 📊 Dashboard

Varável monitorada:

| Variável    | Descrição                                    |
| ----------- | -------------------------------------------- |
| `dbm`       | Intensidade do sinal Wi-Fi medida pelo ESP32 |
| `timestemp` | Registro horário                             |

📎 _O gráfico da dashboard deve exibir a curva de variação do sinal durante os testes._

---

## 📽️ Sistema em Teste

👉 _Vídeo da coleta de sinal_

---

## 📄 Licença

Uso acadêmico – Inteli (2025).
