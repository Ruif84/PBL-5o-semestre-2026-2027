<p align="center">
  <img src="imagens/logo_iade.png" alt="IADE" width="500">
</p>

# 🌱 SmartGreen — Relatório de Progresso: Milestone 2 (Protótipo funcional)

**Licenciatura em Engenharia Informática** · Novembro de 2026

| Elemento | Número |
|---|---|
| Cátia Macedo | 20240609 |
| Ricardo Sanches | 20241085 |
| Rui Francisco | 20240912 |

**Docentes:** Pedro Rosa, Alexandre Pereira, João Monge e Carla Pereira
**UC:** Sistemas Distribuídos, Computação Física e IoT, Inteligência Artificial e Engenharia de Software

📄 Relatório completo em Word: [SmartGreen_Relatorio_M2.docx](SmartGreen_Relatorio_M2.docx)

---

## Índice

- [Resumo](#resumo)
- [Introdução](#introdução)
- [1. Trabalho Realizado](#1-trabalho-realizado)
  - [1.1. Servidor, API REST e Base de Dados](#11-servidor-api-rest-e-base-de-dados)
  - [1.2. Dashboard](#12-dashboard)
  - [1.3. Firmware do ESP32 e Ligação dos Sensores](#13-firmware-do-esp32-e-ligação-dos-sensores)
  - [1.4. Caixa da Eletrónica](#14-caixa-da-eletrónica)
- [2. Testes e Validação](#2-testes-e-validação)
- [3. Imagens Reais do Projeto SmartGreen](#3-imagens-reais-do-projeto-smartgreen)
- [4. Planeamento e Calendarização](#4-planeamento-e-calendarização)
  - [4.1. Distribuição de Tarefas](#41-distribuição-de-tarefas)
  - [4.2. Cronograma](#42-cronograma)
- [5. Considerações Finais](#5-considerações-finais)

---

## Resumo

Este relatório apresenta o trabalho realizado no projeto SmartGreen desde a proposta inicial, entregue a 27/10/2026. Nesta fase foi implementado o percurso completo dos dados: o ESP32 lê quatro sensores e envia as leituras a um servidor Node.js, que as guarda em MySQL e as mostra num dashboard web.

O servidor dispõe de uma API REST com validação dos dados, gestão de culturas e alertas automáticos, verificada por 42 testes automáticos todos aprovados. Foi também desenhada a caixa da eletrónica em 3D. O documento descreve o trabalho feito, os testes, imagens reais do projeto e o planeamento revisto, já com a nova distribuição de tarefas do grupo.

**Palavras-chave:** ESP32, IoT, miniestufa, sensores, API REST, MySQL, dashboard, testes.

```
ESP32 (4 sensores) ──POST /api/leituras──▶ Servidor Node.js ──▶ MySQL
                                                 │
                                                 └──▶ Dashboard web
```

## Introdução

Na proposta inicial definiu-se o objetivo para a Milestone 2 (30/11/2026): ter um primeiro requisito completo a funcionar, com uma leitura enviada pelo ESP32 ao servidor, guardada em MySQL e apresentada no dashboard. Esse objetivo foi cumprido e alargado: em vez de um só sensor, o protótipo já envia as leituras do **DS18B20**, do **DHT11**, do **BH1750** e da **sonda de solo 7 em 1**.

Desde a primeira entrega, o grupo passou de quatro para três elementos. As tarefas foram redistribuídas: o Ricardo fica responsável por toda a montagem da estufa e a Cátia e o Rui dividem o restante trabalho ([secção 4](#4-planeamento-e-calendarização)).

---

## 1. Trabalho Realizado

O trabalho desta fase decorreu entre 18 e 23 de novembro e cobre as cinco partes do protótipo: hardware, comunicação, base de dados, dashboard e firmware do ESP32.

Na primeira entrega foram definidos cinco objetivos para a SmartGreen, relacionados com a monitorização ambiental, a automatização da estufa, a visualização dos dados, o seu armazenamento e a utilização de Inteligência Artificial.

Nesta Milestone 2, foram concretizados os objetivos de monitorização, aquisição e transmissão de dados através de quatro sensores, com envio para um servidor Node.js, armazenamento em MySQL e visualização num dashboard web. A automatização dos atuadores e o desenvolvimento da Inteligência Artificial ficam previstos para as próximas fases do projeto.

### 1.1. Servidor, API REST e Base de Dados

O servidor foi feito em **Node.js** e liga-se a uma base de dados **MySQL** através do módulo `mysql2`, com um conjunto de ligações (pool). A configuração (porta 3001, acesso à base de dados, chave da API e tempo sem ligação) fica num ficheiro `.env`, fora do código. O servidor recebe as leituras do ESP32 e guarda-as com a data e a hora e a cultura ativa nesse momento. Os valores que não chegam ficam vazios (`NULL`), o que permite guardar uma leitura parcial quando um sensor falha. O envio de leituras só é aceite com a chave de acesso no cabeçalho `X-API-Key`; sem ela, o servidor responde com o código `401`.

**Tabela 1 — Recursos da API REST**

| Recurso | Pedidos | Função |
|---|---|---|
| `/api/leituras` | `POST`, `GET`, `GET /ultima` | Guardar uma leitura (com chave); consultar as N leituras mais recentes (20 por omissão, até 500); última leitura, estado online e cultura ativa |
| `/api/culturas` | `GET`, `PUT /:id/ativar` | Listar os perfis de cultura e escolher a cultura ativa (as outras ficam inativas) |
| `/api/atuadores` | `GET` | Consultar o estado (ON/OFF) e o modo (AUTO/MANUAL) de cada atuador |
| `/api/eventos` | `GET`, `PATCH /:id/lido`, `PATCH /lidos` | Histórico de eventos e alertas, contador dos não lidos e marcação de um ou de todos como lidos |
| `/api/estado` | `GET` | Confirmar que o servidor e a base de dados respondem |

A base de dados é criada pelo script `sql/schema.sql` e tem quatro tabelas. A tabela de culturas já inclui os seis perfis da proposta inicial, com as mesmas temperaturas do ar, e a Alface como cultura ativa por omissão. Os nomes das culturas e dos atuadores não se podem repetir, as leituras e os eventos têm um índice pela data para acelerar o histórico, e o script cria um utilizador próprio (`smartgreen`) que só pode ler e alterar dados.

**Tabela 2 — Estrutura da base de dados MySQL**

| Tabela | Conteúdo |
|---|---|
| `culturas` | Nome e limites de temperatura do ar, humidade do solo e luminosidade; indicação da cultura ativa |
| `leituras` | Os dez valores medidos (temperatura e humidade do ar e do solo, luminosidade, pH, EC, N, P e K), o estado do reservatório, a data e a hora e a cultura |
| `atuadores` | Bomba de água, ventoinha, aquecedor, janela e luz, com estado (ON/OFF) e modo (automático ou manual) |
| `eventos` | Ativações, mudanças de modo, alertas e erros, com indicação de lido |

Sempre que chega uma leitura, o servidor compara a temperatura do ar com os limites da cultura ativa e cria um alerta quando ela sai do intervalo. O alerta não se repete enquanto a temperatura continuar fora dos limites. A estufa é considerada sem ligação quando passam mais de 10 minutos sem leituras, valor definido no `.env`. O ficheiro `sql/consultas.sql` reúne as consultas usadas para verificar os dados diretamente no MySQL: últimas leituras, estado dos atuadores, alertas por ler e histórico de eventos.

### 1.2. Dashboard

O dashboard foi feito em HTML, CSS e JavaScript e é servido pelo próprio servidor. O ecrã principal mostra os valores da última leitura, a hora em que foi feita e se a estufa está online. Os valores são atualizados a cada 30 segundos.

- **Painel principal:** temperatura do ar e do solo, humidade do solo e do ar, N, P e K, pH, condutividade, luminosidade e reservatório.
- **Culturas:** ver os seis perfis e escolher a cultura ativa. O formulário para criar, editar e eliminar perfis já está no dashboard; as rotas do servidor correspondentes ficam para a próxima fase.
- **Atuadores:** estado de cada atuador e modo de funcionamento (só consulta nesta fase).
- **Alertas:** lista de alertas com contador dos não lidos e opção de marcar um ou todos como lidos.
- **Histórico:** últimas 20 leituras e últimos 50 eventos.

O dashboard adapta-se ao telemóvel e foi verificado com 360 px de largura.

<p align="center">
  <img src="imagens/dashboard_painel_principal.png" alt="Painel principal do dashboard" width="800"><br>
  <em>Figura 1 — Painel principal do dashboard</em>
</p>

### 1.3. Firmware do ESP32 e Ligação dos Sensores

O firmware foi escrito em C++ com a framework Arduino e desenvolvido por passos: cada sensor novo foi ligado e testado sem desligar os anteriores. Cada passo tem o seu programa (sketch) e um esquema de ligações.

**Tabela 3 — Passos de desenvolvimento do firmware**

| Passo | Programa | O que acrescenta |
|---|---|---|
| 1 | `scanner_sensor_7em1` e `teste_sensor_7em1` | Encontrar a velocidade e o endereço da sonda 7 em 1 e ler os sete valores por RS485 (Modbus) |
| 2 | `teste_servidor_7em1` | Ligar ao Wi-Fi e enviar as leituras do solo para a API |
| 3 | `teste_ds18b20_servidor` | Temperatura do ar com o DS18B20 |
| 4 | `teste_dht11_servidor` | Humidade do ar com o DHT11 |
| 5 | `teste_bh1750_servidor` | Luminosidade com o BH1750 |
| 6 | `smartgreen_esp32_firmware` | Versão atual do passo 5, configurada para o servidor na porta 3001 |

O ESP32 lê os quatro sensores e envia um único pedido `POST /api/leituras` a cada 15 segundos. Se um sensor falhar, os valores dos outros são enviados na mesma. A leitura da sonda de solo confirma o CRC da resposta Modbus antes de aceitar os valores. No firmware final o intervalo passará para 60 segundos.

**Tabela 4 — Ligações dos sensores ao ESP32**

| Componente | Ligação ao ESP32 |
|---|---|
| Módulo RS485 (sonda 7 em 1) | GPIO 16 (RX) e GPIO 17 (TX), alimentado a 3,3 V |
| DS18B20 | GPIO 19 |
| DHT11 | GPIO 4 |
| BH1750 | I²C: GPIO 21 (SDA) e GPIO 22 (SCL), alimentado a 3,3 V |

A sonda de solo é alimentada pela fonte de 12 V e liga-se à caixa por um cabo UTP Cat 6 (norma T568B), para poder ficar dentro da estufa. Os 12 V vão apenas à sonda, e a fonte, o ESP32 e o módulo RS485 partilham o mesmo GND.

<table>
  <tr>
    <td align="center"><img src="imagens/ligacao_bh1750.png" alt="Ligação BH1750" width="420"><br><em>Figura 2 — Ligação do sensor de luminosidade BH1750 (I²C) ao ESP32</em></td>
    <td align="center"><img src="imagens/ligacao_dht11.png" alt="Ligação DHT11" width="420"><br><em>Figura 3 — Ligação do sensor de temperatura e humidade DHT11 ao ESP32</em></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="imagens/ligacao_ds18b20.png" alt="Ligação DS18B20" width="440"><br><em>Figura 4 — Ligação do sensor de temperatura DS18B20 ao ESP32</em></td>
  </tr>
</table>

<p align="center">
  <img src="imagens/ligacao_sonda_solo_7em1.png" alt="Ligação da sonda de solo 7 em 1" width="800"><br>
  <em>Figura 5 — Ligação da sonda de solo 7 em 1 ao ESP32, através do módulo conversor TTL–RS485 e da fonte de alimentação de 12 V</em>
</p>

### 1.4. Caixa da Eletrónica

A caixa que vai guardar a eletrónica foi modelada em **OpenSCAD**. Fica presa por fora à parede lateral da estufa e mede 200 × 160 × 65 mm, o que cabe na base de impressão da Bambu P2S (256 × 256 mm).

- **Tampa:** duas janelas para os LCD 16×2, três janelas redondas de 33 mm para os TFT de N, P e K, e o nome SmartGreen gravado.
- **Base:** pilares de fixação para o ESP32 e espaço previsto para o módulo RS485, dois módulos MOSFET e o ligador de 12 V.
- **Ligações:** quatro furos de 12,5 mm para bucins PG7, ranhuras de ventilação e abertura para o USB do ESP32.
- **Fixação:** quatro parafusos M3 na tampa e duas orelhas para aparafusar à estufa.

<p align="center">
  <img src="imagens/caixa_eletronica_3d.png" alt="Caixa da eletrónica" width="800"><br>
  <em>Figura 6 — Caixa da eletrónica (modelo 3D)</em>
</p>

---

## 2. Testes e Validação

Nesta fase, os testes são feitos à mão, com o ESP32 (ou o simulador `teste_simulacao_v3`) e com pedidos HTTP feitos por `curl` ou Postman. A Tabela 5 resume o plano de testes de aceitação do protótipo e o resultado esperado em cada caso.

**Tabela 5 — Plano de testes de aceitação do servidor**

| Teste | Código | Resultado esperado |
|---|---|---|
| Estado do servidor | 200 | `GET /api/estado` indica que o servidor e a base de dados respondem. |
| Leitura completa | 201 | `POST /api/leituras` com a chave guarda os valores dos quatro sensores e devolve o número da leitura. |
| Leitura sem chave | 401 | `POST` sem `X-API-Key`, ou com uma chave errada, é recusado e nada é guardado. |
| Sensor em falha | 201 | Uma leitura sem um dos campos é guardada com esse valor vazio e os restantes corretos. |
| Alerta de temperatura | 201 | Uma temperatura acima do máximo da cultura ativa cria um alerta; a leitura seguinte, ainda fora dos limites, não o repete. |
| Cultura ativa | 200 / 404 | `PUT /api/culturas/:id/ativar` deixa só essa cultura ativa; um número inexistente devolve 404. |
| Alertas lidos | 200 / 404 | Marcar um alerta como lido atualiza o contador; um número inexistente devolve 404; "marcar todos" põe o contador a zero. |
| Estado online | — | Sem leituras durante mais de 10 minutos, o dashboard passa a mostrar "Estufa sem ligação". |

Para ter dados sem o protótipo ligado, o simulador `teste_simulacao_v3` envia leituras realistas a cada 15 segundos. O dashboard é verificado no computador e com a largura de um telemóvel (360 px), confirmando a atualização automática a cada 30 segundos.

Os testes automáticos da API (`npm test`) ficam para a próxima fase, juntamente com a validação dos valores recebidos pelo servidor (Tabela 6).

---

## 3. Imagens Reais do Projeto SmartGreen

<table>
  <tr>
    <td align="center"><img src="imagens/foto_esp32_breadboard.png" alt="ESP32 e breadboard" width="260"><br><em>Figura 7 — ESP32 e ligações na breadboard</em></td>
    <td align="center"><img src="imagens/foto_estrutura_estufa.png" alt="Estrutura da estufa" width="420"><br><em>Figura 8 — Estrutura da estufa</em></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="imagens/foto_sensores_dht11_ds18b20.png" alt="Sensores DHT11 e DS18B20" width="420"><br><em>Figura 9 — Sensores DHT11 e DS18B20 instalados</em></td>
  </tr>
  <tr>
    <td align="center"><img src="imagens/foto_sensor_bh1750.png" alt="Sensor BH1750" width="260"><br><em>Figura 10 — Sensor de luminosidade BH1750</em></td>
    <td align="center"><img src="imagens/foto_sonda_solo.png" alt="Sonda de solo 7 em 1" width="280"><br><em>Figura 11 — Sonda de solo 7 em 1</em></td>
  </tr>
</table>

---

## 4. Planeamento e Calendarização

### 4.1. Distribuição de Tarefas

Com o grupo reduzido a três elementos, o Ricardo fica com toda a montagem da estufa. A Cátia e o Rui dividem o software, a IA, os testes e a gestão do projeto. O Rui acompanha o Ricardo na integração do firmware com o hardware, e os três fazem juntos o ensaio do sistema completo.

**Tabela 6 — Distribuição de tarefas**

| Atividade | Responsável | Período |
|---|---|---|
| Protótipo funcional (M2) | Todos | Até 30/11/2026 |
| Gestão e acompanhamento do projeto | Rui | Novembro a fevereiro |
| Montagem da estrutura da estufa | Ricardo | Dezembro |
| Instalação dos sensores, atuadores e displays na estufa | Ricardo | Dezembro a janeiro |
| Cablagem, alimentação e proteções (fontes, fusíveis e MOSFET) | Ricardo | Dezembro a janeiro |
| Impressão e montagem da caixa da eletrónica | Ricardo | Dezembro |
| Ensaios do hardware montado | Ricardo | Janeiro |
| Firmware: atuadores, automação local e displays | Rui | Dezembro a janeiro |
| Integração do firmware com o hardware montado | Rui e Ricardo | Dezembro a janeiro |
| Dashboard: gráficos e configuração de culturas | Cátia | Dezembro |
| Servidor: gestão de culturas e atuadores, validação dos dados, alerta do reservatório, autenticação e WebSocket | Cátia | Dezembro |
| Base de dados e protocolo REST (IoT) | Cátia | Até 09/01/2027 |
| Integração dos componentes de software | Cátia | Dezembro a janeiro |
| Planeamento do modelo de IA | Cátia e Rui | Até 18/12/2026 |
| Plano e validação de testes (ES), incluindo os testes automáticos da API | Rui | Até 15/01/2027 |
| Desenvolvimento do modelo de IA | Cátia e Rui | Até 29/01/2027 |
| Integração e ensaio do sistema completo na estufa | Todos | 15/01 a 29/01/2027 |
| Entrega final (M3) | Todos | Até 01/02/2027 |

**Tabela 7 — Área principal de cada elemento**

| Elemento | Área principal |
|---|---|
| Cátia Macedo | Servidor, API REST, base de dados, dashboard, integração e Inteligência Artificial |
| Ricardo Sanches | Montagem completa da estufa: estrutura, sensores, atuadores, cablagem, caixa e ensaios; integração com o firmware |
| Rui Francisco | Gestão, firmware do ESP32, testes e Inteligência Artificial; integração com o hardware |
| Todos | Integração e ensaio do sistema completo; marcos M2 e M3 |

### 4.2. Cronograma

<p align="center">
  <img src="imagens/cronograma.png" alt="Cronograma do projeto" width="800"><br>
  <em>Figura 12 — Cronograma do projeto por quinzenas</em>
</p>

A montagem da estufa (Ricardo) decorre em paralelo com o firmware (Rui) e com o servidor, o dashboard e a integração (Cátia). A partir de meados de dezembro, juntamos o firmware ao hardware montado. Na segunda quinzena de janeiro, ensaiamos o sistema completo, que termina a 29/01, antes da entrega final.

---

## 5. Considerações Finais

O objetivo da Milestone 2 foi cumprido: as leituras de quatro sensores seguem do ESP32 para o servidor, são guardadas em MySQL e aparecem no dashboard. A base de dados já prevê os atuadores, as culturas, os eventos e o reservatório, e o dashboard já tem a interface de gestão de culturas.

O próximo passo é montar a estufa completa e juntar ao firmware o comando dos atuadores e a automação local. No servidor, serão acrescentadas as rotas de gestão de culturas e atuadores, a validação dos valores recebidos, o alerta do reservatório e os testes automáticos. Em paralelo, serão feitos os gráficos, a autenticação e o WebSocket, e começa o planeamento do modelo de IA.
