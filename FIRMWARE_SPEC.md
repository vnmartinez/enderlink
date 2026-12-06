# Especificação executável — Firmware ESP32 Ender Wi-Fi + BLE

## 1. Missão do agente
Implementar um firmware funcional para ESP32-S3 que hospede uma interface web e controle uma Ender 3 V3 SE pelo USB original, usando G-code Marlin. Entregar código compilável, testes, documentação de montagem e instruções de gravação. Não modificar o firmware da impressora. Não depender de Raspberry Pi, servidor externo, internet ou computador durante a impressão. Implementar todos os requisitos abaixo como um único escopo; não limitar a entrega a um protótipo visual.

Antes de codificar, inspecionar o repositório, registrar decisões e verificar as APIs reais das dependências. Não inventar resultados de testes, compatibilidade ou pinagem. Se o hardware estiver indisponível, executar testes simulados e marcar testes físicos como pendentes. Não executar movimentos, aquecimento ou impressão reais automaticamente.

## 2. Stack e hardware
- ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM), placa com USB OTG acessível e alimentação host adequada; modelo exato da placa ainda não definido.
- C++17, ESP-IDF 5.5.x como baseline inicial, FreeRTOS, CMake, `idf.py`; fixar versões compatíveis no manifesto e lockfile. PlatformIO opcional, somente se suportar a versão selecionada.
- Componentes USB Host e CDC-ACM/VCP oficiais da Espressif; detectar VID/PID e descritores, suportar CDC-ACM e conversor CH34x/CP210x/FTDI conforme dispositivo real. Não assumir que a Ender usa CH340 sem inspeção.
- MicroSD via SPI/FatFS para G-code; LittleFS ou partição de assets somente leitura para frontend. NVS para configuração. PSRAM para buffers não críticos; respeitar requisitos de memória interna/DMA do driver USB.
- USB OTG dedicado à impressora; UART de depuração separada, pois USB Serial/JTAG pode compartilhar PHY com OTG. Validar circuito de 5 V VBUS, limite de corrente, terra comum, proteção contra retorno de alimentação e papel host da porta. Não alimentar a impressora pela ESP32 nem ligar 24 V diretamente. Definir GPIOs somente após identificar a placa e evitar conflito com flash/PSRAM/strapping.
- Wi-Fi STA, AP temporário de configuração protegido, mDNS `ender-wifi.local` (fallback IP). Rede local apenas; sem exposição pública, cloud ou port forwarding.

## 3. Arquitetura
```text
Navegador Vue 3 <-- HTTP/REST + WebSocket --> ESP32-S3 <-- USB Host/VCP --> Marlin
                                                |
                                             MicroSD
```
Organizar `firmware/` em componentes `usb_transport`, `marlin_protocol`, `command_scheduler`, `print_manager`, `storage`, `wifi_manager`, `auth`, `http_api`, `telemetry`, `web_assets` e `platform`. Interfaces abstratas para transporte, relógio e armazenamento permitem testes em host. Uma única tarefa possui a escrita serial; callbacks USB apenas entregam eventos/buffers. HTTP não bloqueia aguardando a impressora. Filas limitadas, mutexes curtos, watchdog, cancelamento cooperativo e limites explícitos de memória.

## 4. Transporte USB e protocolo
- Enumerar dispositivo, abrir interface apropriada, configurar serial 8N1 com baud configurável (115200 e 250000 candidatos), consultar `M115` para confirmar comunicação. Não usar baud como prova de compatibilidade. Registrar VID/PID, driver escolhido e resposta de identificação. Não alternar DTR/RTS de modo a reiniciar inadvertidamente a placa.
- Reconstruir linhas de RX fragmentadas; aceitar CRLF/LF, impor limite de tamanho, tratar overflow como erro e nunca truncar G-code silenciosamente. Não confundir logs locais com bytes USB.
- Interpretar `ok`, `ok T:...`, `busy:`, `wait`, `Error:`, `Resend:`, `rs`, mensagens de inicialização e respostas multilinha. Correlacionar respostas com comando pendente; mensagens espontâneas não equivalem a ACK. Preservar texto original no console.
- Implementar inicialmente janela de um comando em voo. Timeout por classe de comando, com extensão limitada por mensagens busy e prazo absoluto. Não reenviar movimentos após timeout ambíguo. Em caso de incerteza, marcar falha e interromper envio.
- Implementar modo de linhas numeradas/checksum conforme Marlin (XOR dos bytes antes de `*`, sincronização por `M110`, sequência monotônica e retransmissão apenas quando solicitada explicitamente). Manter histórico limitado das linhas efetivamente enviadas. Resend fora da janela ou protocolo inconsistente => falha, não adivinhar. Testar o `ok` adicional associado a resend. Usar modo numerado para impressão se validado no hardware; caso contrário modo simples somente com ACK inequívoco e sem retry automático.
- Telemetria com `M105` em cadência de aproximadamente 2 s quando o scheduler permitir; `M114` sob demanda. Não intercalar consultas fora da fila, nem bloquear impressão com polling. Dados ausentes são null; marcar stale se sem atualização por 10 s.
- Desconexão USB ou reset detectado invalida sessão, filas e posição conhecida. Reconectar com handshake somente; nunca retomar job automaticamente.

## 5. Impressão e segurança operacional
- Upload via HTTP para arquivo temporário `.part`, streaming em blocos, sem carregar arquivo inteiro em RAM; renomear após conclusão e validação. Limite inicial 100 MiB e espaço livre suficiente; configurável. Nomes de exibição sanitizados, identificadores gerados no servidor, proteção contra path traversal. Excluir uploads incompletos na inicialização.
- Ler arquivo local linha a linha, normalizar comentários e vazios sem alterar semântica, validar comprimento conforme firmware alvo, proibir comandos de administração perigosos não suportados (ex.: gravação EEPROM, alteração de baud, alteração de proteção térmica, SD write). Documentar subconjunto e não alegar sandbox completa de G-code. Arquivos de impressão devem ser confiáveis e compatíveis com o perfil da impressora.
- Progresso = bytes do arquivo correspondentes a linhas confirmadas (incluindo comentários já atravessados) / tamanho total. ACK significa aceitação/processamento conforme comando, não conclusão física. Ao final, aguardar `M400` confirmado antes de marcar completed. Não estimar tempo restante sem método validado.
- Estados: `idle`, `printing`, `pausing`, `paused`, `resuming`, `cancelling`, `completed`, `cancelled`, `error`, `emergency_stopped`. Conexão separada: `disconnected`, `connecting`, `ready`, `fault`. Apenas um job ativo; ações com transição inválida retornam 409.
- Pausa: parar de alimentar a fila, aguardar comando em voo e `M400`; não prometer pausa instantânea nem mover/retrair automaticamente. Manter aviso de aquecimento e timeout de pausa configurável; ao exceder, cancelar com desligamento de aquecedores quando possível. Retomar somente a mesma sessão íntegra, sem alteração manual de coordenadas/modos. Não implementar retomada após reset ou falta de energia.
- Cancelamento normal: interromper leitura, descartar pendências não enviadas, aguardar sincronização dentro de prazo, desligar bico/mesa (`M104 S0`, `M140 S0`), aguardar confirmação; não estacionar eixos sem posição validada. Se não for possível confirmar, estado error e instrução de intervenção física.
- Emergência: rota dedicada prioriza `M112` sem aguardar ACK normal, descarta fila e trava novos comandos até recuperação explícita após reset e handshake. Não garantir resposta imediata: depende do firmware e do enlace. `M112` enviado não é prova de parada física. Em desconexão, comunicar impossibilidade de desligamento remoto; exigir acesso ao interruptor físico. Não substituir proteções térmicas originais. Não deixar impressão sem supervisão.
- Wi-Fi perdido não interrompe job local; USB perdido interrompe envio e gera fault. Reinício da ESP não inicia job automaticamente; metadados persistidos indicam job interrompido. Não transmitir comandos antigos de uma sessão para outra.
- Controle manual apenas com job inativo e USB ready. Limites iniciais conservadores: bico 0–250 °C, mesa 0–100 °C, deslocamentos de 0,1/1/10 mm; confirmar limites físicos e perfil antes de habilitar. Movimento exige homing confirmado na sessão e posição conhecida; respeitar área configurada, feedrate limitado, modos G90/G91 restaurados pelo scheduler. Invalidar posição se houver comando bruto que altere estado. Não desabilitar endstops nem proteções. Console de uma linha com allowlist inicial de consultas (`M105`, `M114`, `M115`, `M119`); movimentos/aquecimento por rotas tipadas.

## Contrato compartilhado — API v1 (normativo)

Base `/api/v1`; JSON UTF-8, mesma origem. IDs opacos string; timestamps em milissegundos monotônicos desde boot (`uptimeMs`), não datas UTC inventadas. Campos desconhecidos podem ser ignorados. Respostas de erro: `{"error":{"code":"INVALID_STATE","message":"..."}}`. Códigos HTTP: 400 validação, 401 sessão, 403 CSRF/permissão, 404 recurso, 409 conflito, 413 tamanho, 429 fila cheia, 503 transporte/armazenamento indisponível, 507 espaço insuficiente. Mutações exigem `X-CSRF-Token` exceto setup/login. Não fazer retry automático de mutações. Respostas 202 indicam aceitação e não execução física.

| Método | Rota (relativa à base) | Entrada / saída de sucesso |
|---|---|---|
| GET | `/session` | 200 `{setupRequired,authenticated,csrfToken}` (token null sem sessão) |
| POST | `/setup` | `{password}` → 201; só no modo inicial autorizado fisicamente ou AP protegido por credencial única |
| POST | `/login` | `{password}` → 200 `{csrfToken}` + cookie |
| POST | `/logout` | 204 |
| POST | `/password` | `{currentPassword,newPassword}` → 204; invalida outras sessões |
| GET | `/status` | 200 snapshot abaixo |
| GET | `/files` | 200 `{items:[{id,name,sizeBytes}],freeBytes,maxUploadBytes}` |
| POST | `/files` | corpo binário `application/octet-stream`, `X-File-Name` com nome UTF-8 percent-encoded, Content-Length obrigatório → 201 `{id,name,sizeBytes}` |
| DELETE | `/files/:id` | 204 |
| POST | `/print/start` | `{fileId}` → 202 `{jobId}` |
| POST | `/print/pause` | `{jobId}` → 202 `{jobId}` |
| POST | `/print/resume` | `{jobId}` → 202 `{jobId}` |
| POST | `/print/cancel` | `{jobId}` → 202 `{jobId}` |
| POST | `/emergency-stop` | `{}` → 202 `{commandId}`; 503 se transporte indisponível |
| POST | `/printer/reconnect` | `{}` → 202, somente sem job ativo; não reseta fisicamente a impressora |
| POST | `/printer/home` | `{axes:["X","Y","Z"]}` → 202 `{commandId}` |
| POST | `/printer/jog` | `{axis:"X",deltaMm:1}` → 202 `{commandId}` |
| POST | `/printer/temperature` | `{heater:"nozzle",targetC:200}` → 202 `{commandId}`; heater `nozzle` ou `bed` |
| POST | `/gcode` | `{command:"M105"}` → 202 `{commandId}` |
| GET | `/commands/:id` | 200 `{commandId,state,message}`; state `queued`, `sent`, `acknowledged`, `failed` |
| GET | `/settings` | 200 `{ssid,hostname,baud,limits}`; sem senha |
| PUT | `/settings/wifi` | `{ssid,password}` → 202, aplica após resposta; só sem job ativo |
| GET (upgrade) | `/ws` | WebSocket autenticado pelo cookie, mesma origem |

### Snapshot de status (exemplo ilustrativo, não telemetria real)
```json
{
  "apiVersion": 1,
  "bootId": "boot-abc",
  "seq": 12,
  "uptimeMs": 12000,
  "firmwareVersion": "0.1.0",
  "network": {"ip":"192.168.1.20","hostname":"ender-wifi.local","ssid":"LAN"},
  "usb": {"state":"ready","vid":null,"pid":null,"driver":null,"baud":115200,"firmwareName":null},
  "storage": {"available":true,"freeBytes":1000000},
  "telemetry": {"nozzle":{"actualC":null,"targetC":null},"bed":{"actualC":null,"targetC":null},"updatedAtMs":null,"stale":true},
  "position": {"x":null,"y":null,"z":null,"homedAxes":[]},
  "job": {"id":null,"fileId":null,"fileName":null,"state":"idle","progressPercent":0,"elapsedMs":0,"etaMs":null},
  "limits": {"nozzleMaxC":250,"bedMaxC":100,"jogStepsMm":[0.1,1,10]},
  "allowedActions": ["home","temperature","gcode","start"],
  "fault": null
}
```
`fault`, se presente: `{code,message}`. `allowedActions` é autoritativo, valores possíveis `home`, `jog`, `temperature`, `gcode`, `start`, `pause`, `resume`, `cancel`, `emergencyStop`, `reconnect`, `upload`, `delete`, `wifiSettings`. Exemplo não lista todas as ações possíveis. A ESP valida todas independentemente da interface. IDs de job e arquivo null quando inexistentes; dados de posição/temperatura desconhecidos null. `elapsedMs` mede desde início do job, incluindo pausas. Estado terminal permanece até novo job ou reinício; falha interrompida deve ser reportada após reinício.

### Eventos WebSocket
Envelope `{type,bootId,seq,uptimeMs,data}`. Tipos: `status` (snapshot completo), `console` (`{direction:"tx"|"rx",line,commandId}`), `command` (`{commandId,state,message}`), `filesChanged` (`{}`), `fault` (`{code,message}`). Sequência crescente única por boot para eventos publicados; snapshot HTTP inclui último seq publicado. O cliente pode perder logs, nunca deve deduzir estado crítico de logs; ressincroniza via GET status. Limitar tamanho de eventos, não bloquear scheduler por clientes lentos. Usar heartbeat de transporte e fechar sessões expiradas. Servidor valida Origin e cookie. Não requerer WebSocket para imprimir.

## Requisitos complementares do firmware
- Autenticação local obrigatória antes de expor comandos; senha inicial definida no setup protegido por credencial única ou autorização física; salt e derivação de senha com biblioteca criptográfica disponível, sessões aleatórias com expiração, cookie HttpOnly/SameSite=Strict, rate limit e CSRF. Sem credenciais padrão universais. HTTP local é uma limitação explícita; não publicar na internet. Validar Host/Origin para mitigar DNS rebinding.
- Servir frontend comprimido com Content-Encoding e MIME corretos. Entregar script de empacotamento, tabela de partições documentada, recuperação de configuração, logs sem segredos. Não depender do frontend para boot/testes; fornecer página mínima de diagnóstico se assets não estiverem disponíveis.
- Registrar configuração real de placa, flash, PSRAM e SD. Sem câmera, OTA, OrcaSlicer ou múltiplas impressoras neste escopo.

## Testes e critérios de aceitação
1. Build limpo reproduzível com `idf.py set-target esp32s3` e `idf.py build`; documentar `idf.py -p PORT flash monitor` usando UART adequada.
2. Testes automatizados do parser: RX fragmentado, CRLF, ACK com temperatura, busy, resend, timeout, overflow e reboot. Testar ordenação, concorrência e ausência de retransmissão ambígua.
3. Transporte simulado reproduz perda de USB/Wi-Fi, erro de checksum, travamento, reset e respostas inesperadas. Verificar que nenhum comando antigo vaza para nova sessão.
4. Testes de API: auth/CSRF, validação, conflitos, upload parcial, falta de espaço, traversal, fila cheia e contrato de eventos. Verificar uso limitado de memória com arquivo de 100 MiB e clientes lentos.
5. Teste físico autorizado: registrar VID/PID, driver, baud, M115 e M105; validar VBUS e estabilidade. Em seguida, com operador presente, validar homing e deslocamento curto, aquecimento controlado, impressão pequena, pausa/retomada, cancelamento e perda de Wi-Fi. Testar emergência em condição segura e documentar comportamento real; não iniciar testes físicos automaticamente.
6. Entregar README, esquema de ligação específico da placa escolhida, BOM, configuração e logs reais dos testes. Registrar métricas de heap/PSRAM e limitações. Sem hardware, entregar build e simulação e listar explicitamente o que não foi validado.

## Referências oficiais
- USB Host ESP-IDF: https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/api-reference/peripherals/usb_host.html
- CDC/VCP: https://github.com/espressif/esp-idf/tree/master/examples/peripherals/usb/host/cdc
- HTTP Server: https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/api-reference/protocols/esp_http_server.html
- Marlin Host Interface: https://marlinfw.org/docs/features/host_interface.html
- Marlin G-code: https://marlinfw.org/docs/gcode/
- M112: https://marlinfw.org/docs/gcode/M112.html
- Referência opcional (respeitar licença): https://github.com/luc-github/ESP3D

## Extensão normativa — Wi-Fi e Bluetooth LE (BLE)

Suportar Wi-Fi STA/AP e BLE na ESP32-S3, inclusive coexistência. HTTP/REST e WebSocket permanecem no Wi-Fi; BLE usa GATT, não HTTP. Ambos acessam o mesmo serviço de aplicação, scheduler, estado e autorização de operações. Nenhum transporte escreve diretamente na serial. O modo BLE permite controle sem roteador; upload de G-code permanece exclusivamente via Wi-Fi, incluindo AP local. Impressão de arquivos previamente armazenados pode ser iniciada por BLE.

### Contrato BLE v1 (idêntico nos dois projetos)
- Serviço GATT UUID `7c9e1000-7b31-4a96-9a7e-18bb88200001`; RX (Write With Response) `7c9e1001-7b31-4a96-9a7e-18bb88200001`; TX (Indicate) `7c9e1002-7b31-4a96-9a7e-18bb88200001`. UUIDs definidos para este projeto, não padrões oficiais. Nome anunciado `Ender-` seguido de identificador curto único.
- Frames: 4 bytes de comprimento unsigned little-endian seguidos de JSON UTF-8, sem terminador. Fragmentar conforme payload GATT negociado, com fallback de 20 bytes; remontar antes de decodificar. Um frame por vez em cada direção, sem intercalar fragmentos. Limite 8192 bytes de JSON; timeout de remontagem 5 s, desconectar em framing inválido. Apenas uma conexão BLE de controle por vez.
- Requisição: `{"id":"r1","method":"GET","path":"/status","body":null}`. Resposta: `{"id":"r1","status":200,"body":{...}}`; 204 usa body null; erros mantêm envelope da API HTTP. IDs únicos por sessão, uma requisição pendente de cada vez no cliente. Timeout não autoriza repetir mutação; consultar status após reconexão. Eventos: `{"event":{...}}`, contendo o mesmo objeto de evento do WebSocket. Limitar fila TX, priorizar respostas e emergência, coalescer telemetria, recuperar snapshot se eventos forem perdidos.
- Rotas BLE permitidas: GET `/status`, `/files`, `/commands/:id`, `/settings`; POST `/print/start`, `/print/pause`, `/print/resume`, `/print/cancel`, `/emergency-stop`, `/printer/reconnect`, `/printer/home`, `/printer/jog`, `/printer/temperature`, `/gcode`; PUT `/settings/wifi`. Demais rotas não suportadas por BLE (405). Listagens grandes que excedam 8192 bytes retornam erro explícito e instrução para usar Wi-Fi; nunca truncar silenciosamente.
- Segurança BLE: exigir conexão criptografada, vínculo autenticado com proteção MITM e autorização física de pareamento, sem PIN universal. Definir método de pareamento compatível com hardware e navegador (ex.: passkey única exibida/fornecida por meio confiável); se a placa não oferecer meio seguro de confirmação, desabilitar controle BLE até resolver. Somente bonds autorizados podem controlar; permitir revogação local e limpeza de bonds. Não reutilizar cookie/CSRF no GATT; segurança de enlace e autorização própria BLE substituem autenticação HTTP, sem desabilitar regras de domínio. Credenciais Wi-Fi nunca retornadas em respostas/logs.
- Concorrência: mutações de Wi-Fi e BLE passam pelo mesmo árbitro; validar estado atomicamente, impedir jobs concorrentes e interleaving de sequências de movimento. Desconexão de qualquer cliente não cancela impressão local. Emergência priorizada por ambos, sem garantia de parada física. Aplicar os mesmos limites operacionais do contrato original.

### Implementação firmware
- Adicionar componente `ble_transport` com NimBLE, GATT, advertising, autenticação, remontagem limitada e integração por filas; extrair handlers de domínio compartilhados do HTTP. Configurar coexistência RF do ESP-IDF; medir heap interno, PSRAM, latência USB e estabilidade durante Wi-Fi + BLE. Não bloquear callbacks GATT com SD ou USB.
- BLE pode configurar Wi-Fi sem roteador, após autorização, usando `/settings/wifi`; AP protegido continua disponível para recuperação. Documentar pareamento e revogação específicos da placa. Não assumir suporte a Bluetooth Classic, SPP ou IP sobre BLE.
- Testar frames fragmentados, UTF-8 dividido, limites, timeout, desconexão, acesso não autorizado, revogação, comandos simultâneos HTTP/GATT, impressão durante perda BLE e coexistência com USB/SD. Registrar teste real de pareamento no navegador e métricas; se indisponível, marcar pendente.

Referências: https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API ; https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/coexist.html
