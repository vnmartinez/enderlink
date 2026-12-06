# Especificação executável — Frontend Ender Wi-Fi + BLE

## 1. Missão do agente
Implementar interface web real, responsiva, para controlar Ender 3 V3 SE por meio da API de uma ESP32-S3 ligada ao USB da impressora. O navegador não fala USB nem envia G-code diretamente à impressora. Entregar aplicação compilável, testes, mock de desenvolvimento e integração com firmware conforme contrato v1 abaixo. Não criar backend Node em produção, cloud, conta externa ou dependência de internet. Não simular sucesso de ações reais.

Inspecionar repositório, implementar o escopo completo e executar build/testes. Usar mock explicitamente identificado quando o firmware estiver indisponível. Registrar incompatibilidades do contrato e testes físicos pendentes; não afirmar integração sem evidência.

## 2. Stack e distribuição
- Vue 3, TypeScript strict, Vite, Vue Router (hash mode), Pinia, CSS responsivo. Dependências leves, versões fixadas e lockfile. Vitest e Vue Test Utils; Playwright para fluxo ponta a ponta com mock.
- Produção: SPA estática hospedada pela própria ESP32, mesma origem da API, sem CDN, fontes remotas, service worker ou runtime Node. Vite com paths relativos; gerar `dist/`, compactar assets gzip e manifesto de MIME/encoding; orçamento de assets compactados <= 512 KiB, registrar tamanho real. Firmware serve `/` e assets com cache apropriado; index sem cache. Não incluir mocks em build de produção.
- Desenvolvimento: proxy Vite para IP configurado da ESP32 ou servidor mock local; WebSocket proxy; não exigir CORS aberto. Sem dependência de mDNS para funcionar.
- Interface em português brasileiro, desktop e celular; teclado, foco visível, contraste, labels acessíveis, unidades explícitas e confirmação para ações destrutivas. Não depender apenas de cor para estados.

## 3. Arquitetura do frontend
```text
frontend/
  src/
    api/          # cliente HTTP, tipos e erros
    realtime/     # WebSocket e reconexão
    stores/       # sessão, status, arquivos, comandos
    views/        # dashboard, arquivos, controle, console, configurações
    components/   # elementos reutilizáveis
    router/
    mocks/        # apenas desenvolvimento/teste
  tests/
  scripts/        # build/empacotamento de assets
```
Centralizar chamadas HTTP, tipos de contrato, tratamento de erros, timeout e autenticação. Não colocar regras críticas de segurança somente no frontend. Estado da impressora sempre autoritativo no firmware. Não aplicar atualização otimista para impressão, movimento, aquecimento ou parada. Diferenciar comando aceito, concluído e falho.

## 4. Telas e comportamentos
### Dashboard
- Estado Wi-Fi/USB, modelo reportado, IP quando disponível, versão de firmware, estado de impressão e atualização da telemetria.
- Temperatura atual/meta de bico e mesa em °C. Campos null exibem `—`; stale exibe aviso e timestamp relativo. Gráfico local com histórico limitado (ex.: 300 pontos) e lacunas em desconexões; não inventar leituras.
- Job atual, nome, progresso confirmado, tempo decorrido; sem ETA se servidor não informar. Explicar que percentual representa envio confirmado, não posição física. Botões de pausa, retomada e cancelamento condicionados ao estado.
- Parada de emergência destacada com ação imediata, sem modal que atrase envio; diferenciar pedido enviado de parada verificada (esta última não é garantida). Mostrar instrução de desligamento físico em falha de conexão. Não esconder botão em job ativo; indicar indisponibilidade quando não há enlace.

### Arquivos
- Lista de arquivos MicroSD com nome, tamanho, estado e ação de imprimir/excluir. Exibir espaço disponível e indisponibilidade da SD.
- Upload `.gcode` com progresso real de bytes enviados (XHR ou mecanismo equivalente), cancelamento de upload e mensagem de erro. Respeitar limite publicado, não prometer sucesso antes de HTTP 201. Confirmar exclusão e início de impressão; desabilitar exclusão do arquivo em uso.
- Não interpretar/renderizar modelo 3D nesta entrega. Não manter arquivo inteiro em memória do JS quando desnecessário; usar `File` diretamente.

### Controle manual
- Homing por eixo ou todos, jog X/Y/Z com passos 0,1/1/10 mm, indicadores de posição reportada e homing. Movimento relativo com sinais explícitos, sem repetição automática ao segurar botão. Botões desabilitados quando USB indisponível, job ativo, fault ou sem homing conforme ação.
- Controle de temperaturas com inputs numéricos, botão aplicar e desligar; limites recebidos do servidor. Não assumir que alteração aceita significa temperatura atingida. Exibir comandos pendentes/falhas.

### Console
- Histórico TX/RX com timestamps e direção, limite de 500 entradas; texto escapado, nunca HTML injetado. Filtro, copiar e limpar visualização local. Campo de comando de uma linha limitado à allowlist do firmware; nenhuma fila local offline. Indicar comando aceito e resultado correlacionado por commandId.

### Configurações
- Login local, alteração de senha, informações USB (VID/PID/driver/baud quando disponíveis), configuração Wi-Fi e limites de hardware somente conforme API. Mudança de rede exige confirmação e aviso de desconexão; não exibir senha existente. Reconexão manual USB apenas quando servidor permitir. Instruções de acesso via IP/AP se mDNS falhar.
- Não implementar atualização OTA, integração OrcaSlicer, câmera, múltiplas impressoras ou cloud nesta entrega; são fora do escopo.

## 5. Resiliência e segurança
- Sessão por cookie same-origin, CSRF token em mutações conforme contrato, sem guardar senha ou token de sessão em localStorage. Tratar 401 retornando ao login, sem reenvio automático de mutações.
- WebSocket com backoff exponencial 1–30 s, jitter, uma conexão por aba. Ao abrir/reabrir, solicitar snapshot HTTP; reconciliar eventos pelo identificador de boot e sequência. Se houver lacunas, buscar snapshot; ignorar eventos antigos. Polling de status a cada 5 s apenas enquanto WS indisponível. Cancelar timers e listeners no logout/desmontagem.
- Mostrar separadamente indisponibilidade da ESP32, desconexão USB e falha de job. Não interpretar perda do navegador como interrupção da impressão. Bloquear ações quando estado desconhecido; permitir nova tentativa de emergência manual quando conectividade voltar. Nunca repetir automaticamente POSTs de movimento, início ou aquecimento.
- Não expor senha em logs, sanitizar nomes e mensagens, evitar `v-html`. Mostrar que HTTP local não fornece confidencialidade contra observadores da rede; não recomendar port forwarding.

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

## Testes e critérios de aceitação
1. `npm ci`, typecheck, lint, testes e `npm run build` bem-sucedidos; versões Node e dependências registradas. Entregar lockfile e script de empacotamento para firmware.
2. Mock HTTP/WS implementa o contrato integral, incluindo estados, latência, erros, perda de USB/Wi-Fi, dados null e autenticação; banner permanente em desenvolvimento. Mock nunca incluído na distribuição.
3. Testes unitários: validação de inputs, formatação, tipos, reconexão, deduplicação de eventos, estados de botões e comandos sem retry.
4. E2E: setup/login, upload, início, pausa/retomada, cancelamento, emergência, exclusão e sessão expirada. Testar progresso, erros 409/413/503/507, upload interrompido, ausência de telemetria e reinício da ESP.
5. Layout em 360, 768 e 1440 px sem overflow horizontal; navegação por teclado e estados acessíveis. Verificar que build não faz chamadas externas.
6. Integrar `dist/` ao firmware e validar carregamento por IP local, HTTP e WS na mesma origem. Testes físicos só com operador autorizado. Se ESP indisponível, informar integração real pendente.
7. Entregar README com comandos de desenvolvimento, mock, proxy, testes, build e empacotamento, capturas do produto implementado e resultados reais. Não entregar somente telas estáticas.

## Referências
- Vue: https://vuejs.org/
- Vite: https://vite.dev/
- Pinia: https://pinia.vuejs.org/
- Marlin Host Interface: https://marlinfw.org/docs/features/host_interface.html

## Extensão normativa — Wi-Fi e Bluetooth LE (BLE)

Suportar Wi-Fi STA/AP e BLE na ESP32-S3, inclusive coexistência. HTTP/REST e WebSocket permanecem no Wi-Fi; BLE usa GATT, não HTTP. Ambos acessam o mesmo serviço de aplicação, scheduler, estado e autorização de operações. Nenhum transporte escreve diretamente na serial. O modo BLE permite controle sem roteador; upload de G-code permanece exclusivamente via Wi-Fi, incluindo AP local. Impressão de arquivos previamente armazenados pode ser iniciada por BLE.

### Contrato BLE v1 (idêntico nos dois projetos)
- Serviço GATT UUID `7c9e1000-7b31-4a96-9a7e-18bb88200001`; RX (Write With Response) `7c9e1001-7b31-4a96-9a7e-18bb88200001`; TX (Indicate) `7c9e1002-7b31-4a96-9a7e-18bb88200001`. UUIDs definidos para este projeto, não padrões oficiais. Nome anunciado `Ender-` seguido de identificador curto único.
- Frames: 4 bytes de comprimento unsigned little-endian seguidos de JSON UTF-8, sem terminador. Fragmentar conforme payload GATT negociado, com fallback de 20 bytes; remontar antes de decodificar. Um frame por vez em cada direção, sem intercalar fragmentos. Limite 8192 bytes de JSON; timeout de remontagem 5 s, desconectar em framing inválido. Apenas uma conexão BLE de controle por vez.
- Requisição: `{"id":"r1","method":"GET","path":"/status","body":null}`. Resposta: `{"id":"r1","status":200,"body":{...}}`; 204 usa body null; erros mantêm envelope da API HTTP. IDs únicos por sessão, uma requisição pendente de cada vez no cliente. Timeout não autoriza repetir mutação; consultar status após reconexão. Eventos: `{"event":{...}}`, contendo o mesmo objeto de evento do WebSocket. Limitar fila TX, priorizar respostas e emergência, coalescer telemetria, recuperar snapshot se eventos forem perdidos.
- Rotas BLE permitidas: GET `/status`, `/files`, `/commands/:id`, `/settings`; POST `/print/start`, `/print/pause`, `/print/resume`, `/print/cancel`, `/emergency-stop`, `/printer/reconnect`, `/printer/home`, `/printer/jog`, `/printer/temperature`, `/gcode`; PUT `/settings/wifi`. Demais rotas não suportadas por BLE (405). Listagens grandes que excedam 8192 bytes retornam erro explícito e instrução para usar Wi-Fi; nunca truncar silenciosamente.
- Segurança BLE: exigir conexão criptografada, vínculo autenticado com proteção MITM e autorização física de pareamento, sem PIN universal. Definir método de pareamento compatível com hardware e navegador (ex.: passkey única exibida/fornecida por meio confiável); se a placa não oferecer meio seguro de confirmação, desabilitar controle BLE até resolver. Somente bonds autorizados podem controlar; permitir revogação local e limpeza de bonds. Não reutilizar cookie/CSRF no GATT; segurança de enlace e autorização própria BLE substituem autenticação HTTP, sem desabilitar regras de domínio. Credenciais Wi-Fi nunca retornadas em respostas/logs.
- Concorrência: mutações de Wi-Fi e BLE passam pelo mesmo árbitro; validar estado atomicamente, impedir jobs concorrentes e interleaving de sequências de movimento. Desconexão de qualquer cliente não cancela impressão local. Emergência priorizada por ambos, sem garantia de parada física. Aplicar os mesmos limites operacionais do contrato original.

### Implementação frontend
- Abstrair `PrinterTransport` com `request`, `subscribe`, `connect`, `disconnect`, `capabilities`; implementar `HttpTransport` e `BleTransport` (Web Bluetooth API). Stores e views não dependem de transporte específico. Seleção explícita Wi-Fi/Bluetooth; não trocar automaticamente durante mutações. Consultar snapshot após conexão/troca e invalidar estado antigo.
- Web Bluetooth exige contexto seguro (HTTPS ou localhost) e permissão mediante gesto do usuário. A SPA servida em HTTP pelo IP local da ESP não consegue usar Web Bluetooth em condições normais. Entregar duas formas de uso do mesmo build: HTTP local da ESP para Wi-Fi; execução local via servidor estático em `localhost` ou hospedagem HTTPS opcional, sem cloud obrigatório, para BLE. Documentar que a versão localhost exige computador para abrir a interface, mas não para manter a impressão. Não prometer acesso BLE a partir de HTTP em IP privado, nem compatibilidade universal com iOS/Safari/Firefox. Detectar `isSecureContext` e `navigator.bluetooth`, indicar motivo da indisponibilidade e manter modo Wi-Fi funcional. Em frontend HTTPS externo, não presumir acesso HTTP local devido a mixed content/CORS; usar BLE nesse modo e direcionar para interface local ESP para Wi-Fi.
- BLE: botão de conexão acionado pelo usuário via `requestDevice` filtrado pelo serviço, conexão GATT, inscrição em TX antes de enviar RX, fragmentação sequencial e remontagem com limites, desconexão/reconexão explícita e erros do navegador. Não armazenar senhas ou assumir permissões permanentes. Exibir transporte ativo e capacidades; desabilitar upload/exclusão de arquivos, login/setup HTTP e demais rotas indisponíveis no modo BLE, explicando o motivo. Permitir provisionar Wi-Fi por BLE autorizado. Não apresentar controles mock como reais.
- Testar adaptadores com GATT simulado, fragmentação, timeout, eventos, falha de pareamento, navegador incompatível, contexto inseguro, troca de transporte e perda de conexão; validar em Chrome/Edge compatível com hardware real quando disponível. Documentar matriz de compatibilidade efetivamente testada.

Referências: https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API ; https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/coexist.html
