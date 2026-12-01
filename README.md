<div align="center">

# 🌡️ SIMAEP: ESP32 Classroom Monitor

**Monitor ambiental para salas de aula** que mede temperatura, umidade, luz, ruído e qualidade do ar,
com foco no **conforto sensorial dos alunos**, inclusive dos que têm sensibilidades sensoriais.

<img src="modelo3D/image.png" alt="Painel frontal do SIMAEP" width="480"/>

<br/>

[![Site](https://img.shields.io/badge/🌐_Site-SIMAEP-00b4d8?style=for-the-badge)](https://microcontrolador.papaixinho.com.br/)
[![Dashboard](https://img.shields.io/badge/📊_Dashboard-ao_vivo-2e7d32?style=for-the-badge)](https://microcontrolador.papaixinho.com.br/dashboard/)
[![Modelo 3D](https://img.shields.io/badge/🧊_Modelo-3D-6c5ce7?style=for-the-badge)](https://microcontrolador.papaixinho.com.br/3d/)

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-2E2E2E?style=flat-square)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

</div>

---

## 📌 Sobre

Salas de aula barulhentas, abafadas ou mal iluminadas atrapalham a concentração de qualquer aluno, e afetam ainda mais quem tem sensibilidade sensorial. O **SIMAEP** fica na sala, mede o ambiente o tempo todo e avisa quando alguma condição sai da faixa confortável:

- **No local:** display LCD com as leituras e LEDs verde, amarelo e vermelho. Um buzzer toca quando a situação fica crítica.
- **Na web:** cada leitura é enviada por Wi-Fi para um servidor e aparece em um **dashboard**.

O protótipo foi desenvolvido e testado em simulação no [Wokwi](https://wokwi.com/). O próximo passo é montar o hardware físico.

## ✨ Funcionalidades

- 🌡️ **5 grandezas monitoradas:** temperatura, umidade, luminosidade, qualidade do ar e nível de som.
- 🚦 **Semáforo de alerta:** o LED mostra o **pior** estado entre todos os sensores (verde = normal, amarelo = atenção, vermelho = crítico).
- 🔔 **Alarme sonoro inteligente:** o buzzer só dispara depois de **3 leituras críticas seguidas**, para não tocar por causa de uma leitura isolada ou ruído, e desliga sozinho quando o ambiente normaliza.
- 📟 **Display LCD 20x4:** mostra as leituras e qual sensor causou o alerta (por exemplo, `STATUS: TempSom`) ou `:)` quando está tudo bem.
- 🔘 **Botões físicos:** **Power** liga e desliga o sistema, e **Mute** silencia o buzzer. Os botões respondem rápido mesmo entre um ciclo de leitura e outro.
- 📡 **Envio por Wi-Fi:** cada leitura é enviada em JSON por HTTPS (POST) para a API.
- 📊 **Dashboard web** com o histórico de leituras (PHP + MySQL).
- 🧊 **Caixa modelada em 3D** (`.stl`), pronta para impressão.

## 🏗️ Arquitetura

<div align="center">
  <img src="Diagrama.png" alt="Diagrama de blocos" width="640"/>
</div>

```text
 Sensores ──▶ ESP32 ──▶ LCD + LEDs + Buzzer          (alerta local)
                │
                └── Wi-Fi · HTTPS POST (JSON) ──▶ api/dados.php ──▶ MySQL ──▶ Dashboard web
```

Exemplo de leitura enviada pelo ESP32:

```json
{ "temperatura": 24.0, "umidade": 58.0, "luminosidade": 2100, "qualidade_ar": 2800, "nivel_som": 900 }
```

## 🚦 Faixas de classificação

| Grandeza | 🟢 Normal | 🟡 Atenção | 🔴 Crítico |
|---|---|---|---|
| **Temperatura** | acima de 0 até 26 °C | 26 a 45 °C | ≤ 0 °C ou > 45 °C |
| **Umidade** | 40 a 70 % | 12 a 40 % | ≤ 12 % ou > 70 % |
| **Luminosidade** (LDR, leitura analógica) | 1366 a 2730 | — | ≤ 1365 (muito claro) ou > 2730 (escuro) |
| **Qualidade do ar** (MQ2, leitura analógica) | ≤ 3132 | 3133 a 3665 | > 3665 |
| **Nível de som** (leitura analógica) | ≤ 1500 | 1501 a 3000 | > 3000 |

> A faixa de temperatura amena segue referências de conforto térmico (NR-17 / ISO 9241). A faixa ideal de umidade (40 a 70 %) segue referências de conforto e saúde.

## 🔌 Componentes e pinagem

<table>
<tr><td valign="top">

| Qtd | Componente | Função |
|---|---|---|
| 1 | ESP32 | Microcontrolador |
| 1 | DHT22 | Temperatura e umidade |
| 1 | MQ2 ¹ | Qualidade do ar |
| 1 | LDR | Luminosidade |
| 1 | Potenciômetro ² | Simula o sensor de som |
| 1 | LCD 20x4 I2C | Display |
| 3 | LEDs (verde, amarelo, vermelho) + resistores | Alerta visual |
| 1 | Buzzer | Alerta sonoro |
| 2 | Push buttons | Power e Mute |
| 1 | Half breadboard | Montagem |

</td><td valign="top">

| Pino | Ligação |
|---|---|
| GPIO 4 | DHT22 (dados) |
| GPIO 34 | LDR |
| GPIO 35 | MQ2 |
| GPIO 32 | Som (potenciômetro) |
| GPIO 25 | Buzzer |
| GPIO 12 | LED verde |
| GPIO 13 | LED amarelo |
| GPIO 14 | LED vermelho |
| GPIO 27 | Botão Power |
| GPIO 33 | Botão Mute |
| I2C | LCD 20x4 |

</td></tr>
</table>

¹ Substitui o MQ135, que não existe no Wokwi.
² Substitui o microfone KY-038, que não existe no Wokwi.

Os botões usam o pull-up interno do ESP32 (`INPUT_PULLUP`), então não precisam de resistor externo. A lista detalhada está em [`componentes.md`](componentes.md), e a montagem completa em [`diagram.json`](diagram.json).

## 🚀 Como rodar

A simulação roda localmente no **VS Code**, o que evita depender da fila do servidor do Wokwi.

1. Instale o [VS Code](https://code.visualstudio.com/) com as extensões **PlatformIO** e **Wokwi Simulator**.
2. Clone o repositório e abra a pasta no VS Code.
3. As bibliotecas estão em [`libraries.txt`](libraries.txt): `DHT sensor library` e `LiquidCrystal I2C`. A `WiFi.h` já vem com o ESP32.
4. Inicie a simulação pelo **Wokwi Simulator**.
5. Acompanhe a conexão Wi-Fi e os dados enviados pelo **Serial Monitor** (115200 baud).

**Servidor (opcional, para hospedar o seu próprio):** crie a tabela com [`site/banco/schema.sql`](site/banco/schema.sql), publique a pasta `site/` num servidor PHP + MySQL e troque `serverURL` no `sketch.ino` pelo endereço do seu `api/dados.php`.

## 🗂️ Estrutura

```text
├── sketch.ino            # Firmware do ESP32
├── diagram.json          # Circuito para o Wokwi
├── libraries.txt         # Bibliotecas usadas
├── componentes.md        # Lista detalhada de hardware
├── Diagrama.png          # Diagrama de blocos
├── modelo3D/             # Caixa do protótipo (.stl) e imagens
└── site/
    ├── index.html        # Página institucional
    ├── dashboard/        # Dashboard com as leituras (PHP + MySQL)
    ├── 3d/               # Visualização interativa do modelo 3D
    ├── api/dados.php     # Endpoint que recebe os dados do ESP32
    ├── banco/schema.sql  # Tabela "leituras"
    └── imagens/          # Logos do projeto
```

## 🧊 Modelo 3D

<div align="center">
  <img src="modelo3D/simaep_aberto.png" alt="Caixa do SIMAEP aberta, com a placa e os sensores" width="560"/>
</div>

Os arquivos `simaep_base.stl` e `simaep_tampa.stl`, na pasta [`modelo3D/`](modelo3D), estão prontos para impressão 3D. Para girar o modelo no navegador, abra a [visualização interativa](https://microcontrolador.papaixinho.com.br/3d/).

## 📈 Status

- [x] Integração dos sensores
- [x] Display LCD
- [x] Alertas visual (LEDs) e sonoro (buzzer)
- [x] Botões de Power e Mute
- [x] Envio por Wi-Fi (HTTPS POST)
- [x] Backend PHP + MySQL e dashboard web
- [x] Página institucional e visualização 3D
- [x] Modelagem 3D da caixa
- [ ] Migração para hardware físico (MQ135 e microfone reais)

---

<div align="center">

Feito por **Felipe Ramos**: [GitHub](https://github.com/Framos44) · [LinkedIn](https://www.linkedin.com/in/felipe-domingos-ramos-2745692a8)

</div>
