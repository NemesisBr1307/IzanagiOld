# Izanagi — especificação técnica do MVP

**Revisão 2 · MVP local para Windows 10/11 x64** (`x86_64-pc-windows-msvc`). A linha de base do repositório é `a5b638e7354719a7d2fff5781cd1d3116731b42d`, com README e licença GPLv3. Os lotes B0–B10 entregam e homologam o gravador offline. B11–B13 são extensões posteriores, desativadas por padrão e sem dependência de conta para o núcleo. Os critérios de teste são propostas, salvo as verificações explicitamente registradas em 12.3.

O usuário escolhe onde guardar as últimas horas de jogo, arma a captura e fecha a janela para liberar a GUI. Ao voltar, encontra as sessões por jogo e pode exportar uma seleção com áudio mixado ou separado. Identificação de falantes e envio ao Drive ficam disponíveis apenas com as respectivas extensões.

## 1. Decisões e limites verificáveis

| Decisão | Consequência observável |
|---|---|
| Um `izanagi.exe` com modos `--daemon` e `--ui` | A bandeja e os atalhos pertencem ao processo do usuário na sessão interativa. Ao fechar a janela ou escolher Enviar à bandeja, termina o processo da interface, incluindo o dispositivo wgpu. |
| Todo código do aplicativo em Rust | Reimplementar o comportamento do C++ via `windows`. Nenhum fonte C/C++ próprio, ponte FFI do Ikelos, SDK proprietário redistribuído, backend remoto ou executável de mídia auxiliar. Win32, WinRT, drivers e SQLite são componentes nativos de terceiros. |
| fMP4 com fragmentos de cerca de 5 s | Um fluxo de vídeo e quatro AAC contínuos. Três são fontes isoladas e o quarto é a mixagem pronta. Ambos os formatos de saída usam cópia de amostras. |
| Captura automática restrita à janela | Na dúvida, suspender. Nunca migrar de uma janela para o monitor silenciosamente. |
| Tempo comum monotônico | Cortes e eventos usam o tempo da captura. A interface distingue lacunas, previsões aproximadas e dados indisponíveis. |
| Integrações opcionais | Sem telemetria, transmissão, servidor permanente, overlay ou rede herdada. Só OAuth autorizado, Drive e IPC local. Sem Tauri, WebView2, Node, Electron, WebRTC ou LiveKit. |

**Compatibilidade.** Testar recursos em execução. Referência mínima de vídeo automático em Windows 10 1903+ com [CreateForWindow](https://learn.microsoft.com/en-us/windows/win32/api/windows.graphics.capture.interop/nf-windows-graphics-capture-interop-igraphicscaptureiteminterop-createforwindow), `GraphicsCaptureSession::IsSupported`, D3D11 e Media Foundation disponíveis. Em edições N, indicar ausência do Media Feature Pack quando aplicável. Para [Application Loopback](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/applicationloopbackaudio-sample/) o mínimo documentado é build 20348. Windows 10 22H2 comum (19045) fica abaixo desse mínimo. Fazer prova de ativação e captura por PID, mostrar a capacidade real e oferecer vídeo e microfone em modo reduzido. Exigir uma máquina compatível, tipicamente Windows 11, para homologar as três fontes. Nunca simular isolamento com o mix do dispositivo.

**Perfil inicial proposto.** SDR, até 1920×1080, 60 fps, H.264 a 12 Mbit/s, AAC-LC estéreo a 128 kbit/s por fluxo, duas horas, 15 GB decimais e 2 GB livres de reserva. Mostrar e permitir alterar antes de armar. Microfone, identificação por Discord e publicação por link exigem escolhas explícitas. HEVC, HDR, injeção no jogo, edição multicâmera, sincronização da biblioteca inteira e transmissão ficam fora.

## 2. Estrutura e responsabilidades

```text
izanagi/
  Cargo.toml, Cargo.lock, LICENSE, README.md
  specs/mvp-izanagi.md
  migrations/001_initial.sql
  assets/tray.ico
  src/
    main.rs                   argumentos, instância por SID e sessão, despacho
    lib.rs                    tipos e serviços testáveis
    daemon/{mod,actor,clock,config,shutdown}.rs
    platform/{mod,tray,hotkeys,priority,credentials,clipboard}.rs
    ipc/{mod,protocol,pipe,client,server}.rs
    detect/{mod,foreground,windows,process,rules}.rs
    capture/{mod,types,sources,d3d11,wgc,session}.rs
    encode/{mod,mft,video,nv12,nal,aac}.rs
    audio/{mod,process_loopback,microphone,resample,mixer}.rs
    media/{mod,init,fragment,samples,remux}.rs
    store/{mod,index,writer,retention,recovery,thumbnails}.rs
    discord/{mod,pipe,rpc,voice}.rs
    drive/{mod,oauth,folders,upload,permissions}.rs
    ui/{mod,settings,timeline,preview,export}.rs
  tests/{capabilities,detector,ring,recovery,protocol,foreground,fragment,audio,remux,preview,windows_hw,voice,drive}.rs
  tests/fixtures/README.md   geração dos vetores sintéticos, sem gravações reais
```

Um pacote Cargo com biblioteca e um binário. Os nomes entre chaves indicam arquivos individuais. Compilar o executável release como subsistema Windows e incorporar o ícone via `include_bytes!`. Sem dependência de caminho, código, serviço, configurações ou processo do Ikelos. Conservar avisos e verificar a licença de qualquer trecho efetivamente copiado.

- `egui` reexportado por `eframe`, `default-features = false`, `wgpu` e `default_fonts`. Configurar a instância wgpu explicitamente com `Backends::DX12` e `PowerPreference::LowPower`, sem varredura Vulkan/GL. Solicitar adaptador compatível com a superfície, preferir iGPU e registrar LUID efetivo. A preferência não garante a escolha do SO. Medir ativação da GPU dedicada em notebook híbrido. Se falhar, manter bandeja e captura e explicar a falha da UI. O daemon nunca cria instância wgpu.
- Manter `tray-icon` conforme o requisito original, com message pump Win32. Auditar `muda` e versões transitivas de `windows-sys` via `cargo tree -d`. A origem da crate e versões paralelas de bindings não implicam runtime Tauri. Isolar tipos de menu em `platform/tray.rs`. Proibir dependências de runtime `tauri`, `wry` e WebView2. Medir tamanho e handles antes de substituir por `Shell_NotifyIconW`.
- Núcleo com `serde`, `serde_json`, `crossbeam-channel`, `rusqlite`, `image` só com JPEG, `sha2` para SHA-256 e `base64` para Base64URL sem padding. `BCryptGenRandom` com `BCRYPT_USE_SYSTEM_PREFERRED_RNG` fornece capacidades, request keys de 128 bits, UUIDs com versão/variante ajustadas e, nas extensões, state e verifier. Falha de geração aborta a operação. Para IPC local usar Win32 overlapped. Restringir `tokio` a `discord-rpc` e `drive`, e `reqwest` com TLS e streaming ao OAuth e upload dessas features opcionais.
- [rubato 0.16.2](https://docs.rs/rubato/0.16.2/rubato/) com `SincFixedIn` e buffers pré-alocados por relógio. [mp4-atom](https://docs.rs/mp4-atom/latest/mp4_atom/) para leitura/escrita tipada de caixas, incluindo `Moof`, `Trun`, `Esds`, `Edts`, `Elst` e `Co64`. Em B0 fixar no lock a versão que passar no teste de ida e volta de AVC/AAC e offsets de 64 bits. Adaptadores locais limitados a índices, interleaving, offsets e payloads em streaming. Se uma caixa não preservar os campos necessários, bloquear B6 até testar correção mínima ou alternativa em Rust. Não implementar um muxer geral do zero.
- `rusqlite` com `bundled` incorpora o SQLite oficial (C de terceiro) no binário. A exigência de Rust integral se aplica ao código autoral. Se abranger a árvore inteira de dependências, há conflito com SQLite via `rusqlite`. Registrar esse limite na distribuição. Nenhum compilador, runtime web ou SQLite separado no PC do usuário.
- Partir de `windows = "0.58"` e `windows-core = "0.58"` alinhados. Fixar a resolução em `Cargo.lock`. Conservar `implement`, `Foundation`, `Graphics`, `Graphics_Capture`, `Graphics_DirectX`, `Graphics_DirectX_Direct3D11`. Com prefixo `Win32_`, começar com `Foundation`, `Graphics_{Direct3D,Direct3D11,Dwm,Dxgi,Dxgi_Common,Gdi}`, `Media_{Audio,KernelStreaming,Multimedia}`, `Security`, `System_{Com,Com_StructuredStorage,Diagnostics_ToolHelp,Threading,Variant,WinRT,WinRT_Direct3D11,WinRT_Graphics_Capture}` e `UI_{Input_KeyboardAndMouse,Shell,WindowsAndMessaging}`. Expandir chaves individualmente no manifesto.
- Incluir `Win32_Media_MediaFoundation`, `Win32_UI_Accessibility`, `Win32_Security_Cryptography`, `Win32_Security_Credentials`, `Win32_Security_Authorization`, `Win32_System_{Pipes,IO,Performance,Memory,DataExchange}` e `Win32_Storage_FileSystem`. Validar a compilação das APIs em B0. Não trazer XML, notificações WinRT, DirectWrite ou Direct2D apenas por estarem na referência.

### 2.1 Execução e orçamento

O processo sem argumentos encontra o daemon por mutex local e pipe. Se ausente, inicia `--daemon`, aguarda o handshake e pede `OpenUi`. O daemon mantém no máximo uma UI, inicia o próprio executável com `--ui` ou foca o existente. Abertura automática com o Windows, quando ativada, usa somente `--daemon`. Sem serviço na sessão 0 ou privilégio de administrador.

| Dono | Trabalho e limites iniciais |
|---|---|
| Thread Win32 | Manter ícone, menu, hotkeys, hook e tratamento de bloqueio/suspensão. Os callbacks postam mensagens e retornam. Recriar ícone após reinício do Explorer. |
| Ator do daemon | Único dono do estado de gravação e da geração ativa. Caixa de 128 comandos, parada e invalidação de foco com sinal dedicado prioritário. |
| Worker de vídeo MTA | Um contexto imediato D3D11 por pipeline. Pool WGC de 3, até 4 texturas NV12 próprias em uso normal e 2 slots STAGING de 160×90. Descartar frame bruto atrasado antes de codificar. |
| Workers de áudio e mixer | Buffer máximo de 250 ms por entrada, blocos de 10 ms. Sem bloqueio por disco, GUI ou rede. |
| Escritor e índice | Até 16 MiB de pacotes comprimidos em trânsito e um fragmento em construção limitado por bytes. SQLite com um escritor serial. Sem descarte silencioso de pacotes codificados. |
| Leitores e integrações | Um remux e um upload simultâneos, JPEG pendente no máximo 2, streaming por blocos. Progresso coalescido. UI pagina a janela visível. |

Se o consumidor de mídia saturar, fechar no último ponto íntegro, registrar lacuna e retomar com IDR após recuperação. Primeiro reduzir miniaturas e suspender tarefas não essenciais. Alocar pools conforme resolução e contabilizar memória GPU separadamente. Metas iniciais em release, sem UI, no perfil H.264 por hardware, por máquina de referência documentada: até 50 MiB de Private Bytes ocioso e 180 MiB durante gravação estável, variação da mediana menor que 20 MiB entre os minutos 10 e 120. Medir também Working Set, VRAM, CPU, uso do motor Video Encode, frames perdidos e p95 de tempo de frame do jogo com e sem gravação. São metas a medir.

Inicializar e desfazer COM/WinRT na thread correspondente. Parear `MFStartup` com `MFShutdown` depois de drenar workers. Restringir `unsafe` a adaptadores pequenos com contratos de vida útil, RAII e testes de erro. Não passar ponteiros COM crus entre threads. Usar prioridade normal por padrão, MMCSS para áudio, elevação temporária e reversível somente no worker crítico se houver perdas mensuradas. Nunca modificar processos do jogo ou Discord, nem usar prioridade de tempo real.

## 3. Matriz de porte dos 16 arquivos

Caminhos relativos a `src-tauri/` do Ikelos. `nc/` abrevia `src/native_capture/`. A coluna “direto” identifica corpos ou valores que podem ser conservados após ajustar imports e visibilidade. Traço indica reimplementação ou exclusão. Nenhum arquivo deve ser incorporado inteiro ao build.

| Origem | Direto | Refatorar e destino | Descartar |
|---|---|---|---|
| `nc/mod.rs` | — | Separação por backend e `cfg(windows)` em `capture/mod.rs`. Expor `CaptureSource` e `Capabilities`. | Fachada `*_cmd`, `Channel`, gerenciador WebRTC. |
| `nc/types.rs` | `compute_ultrawide_16_9_crop` e seu teste | Adaptar `NativeGpuAdapter`, `NativeCaptureSource` e estatísticas para tipos internos, identificar janela e encoder efetivo. | `encode_base64`, `rgba_base64`, peers e `compute_wallclock_frame_duration` como relógio de mídia, pois divide tempo de emissão por lote. |
| `nc/encoder.rs` | `compute_target_encode_size` | Substituir `MfEncoderConfig`, `MfEncoderInfo` e `MfH264Handle` por `VideoEncoder` com entrada D3D11 e saída de amostras temporizadas. | ABI `mf_h264_*`, buffers de erro C, `MfCursorOverlayHandle` e timer global permanente. |
| `nc/sources.rs` | `vendor_name`, `is_ignored_shell_class` | Portar `probe_gpu_adapters`, `resolve_uwp_child_process`, enumeração e `prefer_hardware_dxgi_adapter`. Confirmar LUID e MFT funcionando. | Inferir suporte ao encoder pela presença de GPU, IDs de apresentação como identidade. |
| `nc/wgc.rs` | — | Adaptar `WgcWindowCapturer`, `init_wgc_window_capturer`, `run_wgc_tick` e `Drop`. Manter pool livre de dispatcher, fechamento de frames, resize e textura própria, extrair tempo da fonte. | Composição manual de cursor, ocultação de borda e falhas WinRT ignoradas. |
| `nc/dxgi.rs` | — | Extrair somente `create_d3d11_for_adapter` e `ensure_gpu_frame_copy` para `d3d11.rs`. | `DxgiDuplicator`, `init_dxgi_duplicator`, `run_dxgi_tick`, captura do monitor e composição do cursor. |
| `nc/gdi.rs` | — | Nenhum backend GDI no MVP. | `PrintWindow`, `GdiD3d11Uploader`, captura do desktop e thumbnails Base64. |
| `nc/session.rs` | — | Preservar intenção de `ActiveNativeCapture::stop` com sinal e join. Dividir `NativeCaptureManager::start` em ator, produtor de frames, MFT e escritor. | Watchers, peers, ajuste por rede, pausa por falta de espectadores, canal Tauri e fallback GDI desktop. |
| `nc/stub.rs` | — | Substituir por fontes sintéticas e relógio falso nos testes. Retornar `UnsupportedPlatform` ao iniciar fora do Windows. | API duplicada com comandos de preview e streaming. |
| `native/mf_h264_encoder.cpp` | — | Reescrever `MfH264Encoder`, `configure_mft`, `convert_bgra_to_nv12`, `build_input_sample`, `pump_async_events`, `contains_idr_nalu` e `scan_annexb_param_sets` em `encode/`. Acrescentar DTS, configuração MP4 e drain. | C++, `extern "C"`, shaders de `CursorOverlay`, GOP voltado a transmissão e dependência de headers repetidos em banda. |
| `build.rs` | — | Deixar a vinculação Win32/MF a cargo dos bindings. | `cc::Build` para `mf_h264_encoder.cpp` e `mf_camera_capture.cpp`, lista manual de libs e `tauri_build::build`. Sem `build.rs` autoral no MVP. |
| `src/audio_loopback.rs` | `collect_ancestor_pids`, `collect_descendant_pids`, `deduplicate_process_tree_roots` | Adaptar `ActivationHandler`, `activate_process_loopback_client`, `sync_workers_map`, `run_pid_capture_worker` e `decode_sample_f32`. Pedir posição QPC em `GetBuffer`, adicionar mic e AAC. | Captura de sistema/complemento, modo música, Opus, WebRTC e comandos. |
| `src/global_shortcuts.rs` | `parse_accelerator_win32`, `parse_virtual_key` e testes de parsing | Manter `RegisterHotKey`, `MOD_NOREPEAT` e loop `WM_HOTKEY`, remapear IDs para salvar últimos N segundos, armar e abrir. | `AppHandle`, `emit`, ações de sala e DTOs antigos. |
| `src/tray.rs` | `mark_allow_exit` com `AtomicBool` e `Ordering::Release` | Leitura Acquire no daemon. Substituir `should_hide_to_tray_on_close`, `setup_system_tray` e restauração por `tray-icon` e processo descartável. | `Wry`, menus Tauri, estados de sala, esconder janela residente. |
| `src/sharing_banner.rs` | — | Usar só a intenção de `disable_eco_qos_for_handle` e `SetPriorityClass` no próprio processo, sob medição. A referência de `SetThreadPriority` fica em `session.rs`. | Enumeração de descendentes, manipulação de barras, `SharingBannerGuard` e polling. |
| `Cargo.toml` | Linha `0.58` de `windows` e `windows-core`, `serde` com derive e `reqwest` 0.12 como ponto de partida | Selecionar features da seção 2, revisar dependências e perfil release. | Identidade Ikelos, `tauri*`, `cc` direto, `webrtc`, `rusty-opus`, `prost` e `tokio-tungstenite`. |

## 4. Contrato do daemon e da interface

**Transporte.** Named pipe `\\.\pipe\izanagi-v1-<sid>-<session>`, acesso por DACL ao SID de logon, `PIPE_REJECT_REMOTE_CLIENTS`, primeira instância exclusiva. Validar usuário e sessão do par e PID do servidor esperado. Para operações privilegiadas aceitar apenas a UI lançada pelo daemon, com capacidade aleatória passada por handle herdado restrito. O iniciador externo só pode pedir `OpenUi`. Sem tokens em argumentos ou logs.

Manter pelo menos duas instâncias simultâneas com `FILE_FLAG_OVERLAPPED`. Uma atende à UI persistente e outra aceita `OpenUi` efêmero. Repor o listener antes de despachar trabalho, limitar conexões e cancelar I/O pendente com `CancelIoEx` ao encerrar.

**Lançamento.** Criar canal anônimo de uso único para entregar a capacidade de 256 bits. Somente a ponta de leitura temporária é herdável. Em `CreateProcessW` usar caminho absoluto do próprio EXE, `STARTUPINFOEXW`, `EXTENDED_STARTUPINFO_PRESENT` e `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` contendo exclusivamente essa ponta, com `bInheritHandles=TRUE`. Serializar criação de filhos, manter todos os demais handles não herdáveis e desfazer os temporários inclusive em erro. Demais lançamentos sem herança. A UI lê o segredo uma vez, fecha a ponta e autentica a conexão vinculada ao PID criado. Nunca colocar o segredo na linha de comando. Testar com handle sentinela e arquivo aberto para exclusão.

**Foco.** O iniciador elegível valida o PID do servidor, chama [AllowSetForegroundWindow(daemon_pid)](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-allowsetforegroundwindow) e logo envia `OpenUi`. O daemon restaura com `SW_RESTORE` e solicita foco para o HWND validado, ou delega à UI pelo PID. A concessão pode expirar com nova entrada. Se negada, usar `FlashWindowEx` e aguardar o usuário. Não roubar foco durante captura.

Prefixar cada JSON UTF-8 com comprimento `u32` little-endian de até 1 MiB. Ler parcialmente até completar, limitar clientes e tempo de handshake a 3 s. Versão major incompatível encerra conexão com erro. Campos novos opcionais são ignorados. Usar IDs opacos de texto e inteiros de 64 bits para tempos e bytes. Exemplo de troca, com valores ilustrativos:

```json
{"v":1,"id":"a1","cmd":"Export","args":{"plan_id":"p72","session_id":42,"in_ms":12500,"out_ms":30200,"mode":"mixed","upload":true,"request_key":"783d6d06-9677-409d-87b4-f1033db8553d"}}
{"v":1,"id":"a1","ok":true,"result":{"export_id":9,"actual_in_ms":12000,"actual_out_ms":30200}}
{"v":1,"seq":201,"event":"ExportChanged","data":{"export_id":9,"state":"remuxing","progress":0.35}}
```

| Pedido | Resposta e efeito |
|---|---|
| `Hello{supported_versions,last_seq,instance}`, `GetSnapshot` | Identificador da instância, versão, seq atual, revisão de configuração, capacidades, estado, jogo, espaço, falhas e tarefas ativas. Reconectar com snapshot se perder evento ou trocar instância. |
| `SetConfig{expected_revision,patch}` | Validar limites, conflitos, permissões e diretórios. Persistir atomicamente ou retornar `RevisionConflict`. Nova pasta ou codec vale na próxima sessão, com fechamento controlado se solicitado. |
| `Arm{enabled}`, `SaveLast{duration_ms,request_key}` | Armar ou suspender. No atalho, reservar imediatamente a janela disponível e fixar o instante do clique conforme 8. Não esperar confirmação da GUI. |
| `Timeline{from_utc_ms,to_utc_ms,cursor,limit}`, `Voice{session_id,from_ms,to_ms,cursor}` | Páginas de até 500 itens, intervalos de mídia, cor, lacunas e vozes com estado inicial. Usar cursor ordenado por tempo e ID. |
| `ListThumbnails{session_id,from_ms,to_ms,cursor,limit}`, `PreviewBatch{ids}` | Até 128 descritores `{thumbnail_id,segment_id,timestamp_ms,width,height}` por página. Retornar JPEGs em Base64 por ID, total enquadrado ≤ 1 MiB, com cursor, ou `Gone` por item. O daemon resolve a raiz original por sessão e fecha os handles antes de responder. |
| `PlanExport{session_id,in_ms,out_ms,mode,request_key}`, `ReleasePlan{plan_id}`, `Export{plan_id,session_id,in_ms,out_ms,mode,upload,request_key}` | Plano reservado com TTL, intervalos reais, lacunas removidas e estimativa. Consumir atomicamente ou liberar ao desistir. Repetição idêntica retorna o mesmo job. |
| `Cancel{export_id}`, `RetryUpload{export_id}`, `Connect{provider}`, `Disconnect{provider}` | Confirmação assíncrona. Cancelar publicação não apaga MP4 local. Revogar e limpar credenciais ao desconectar. |
| `CloseUi`, `QuitDaemon` | Primeiro libera apenas a GUI. Segundo exige ação explícita Sair e dispara encerramento ordenado. |

Todo pedido recebe resposta pelo `id` ou `{v,id,ok:false,error:{code,retryable,message}}`. Códigos estáveis incluem `Busy`, `InvalidRange`, `Expired`, `DiskFull`, `Unsupported`, `AuthRequired` e `ShareDenied`. Eventos `StateChanged`, `SegmentCommitted`, `Evicted`, `VoiceChanged`, `StoragePressure`, `ExportChanged`, `IntegrationChanged` e `Fault` têm sequência crescente por instância. Progresso até 4 Hz. Desconectar consumidor lento ao exceder 256 mensagens ou 2 MiB e refazer snapshot. Nunca bloquear a captura.

**Ciclo da UI.** `WM_SIZE/SIZE_MINIMIZED`, Win+D e Alt+Tab preservam o processo, barra de tarefas e seleção. Suspender repaints, prefetch e leituras não essenciais enquanto minimizada. Restaurar sem novo adapter. `WM_CLOSE` ou “Enviar à bandeja” salva estado, libera o plano, cancela leituras, fecha viewport, sai do loop e termina `--ui`. Explicar no botão que fechar libera memória. Queda da UI equivale a desconexão. A bandeja oferece Abrir, Gravar automaticamente, Salvar últimos N segundos e Sair. `allow_exit=false` mantém o daemon. Somente Sair ou encerramento da sessão Windows marca o flag, desarma hooks, bloqueia amostras novas, drena MFTs, finaliza fragmento válido, persiste tarefas, fecha banco e remove ícone. Em timeout, deixar pendências recuperáveis. Não depender de `Drop` para resistência a crash.

## 5. Detectar o jogo e proteger a área de trabalho

Instalar `SetWinEventHook(EVENT_SYSTEM_FOREGROUND, EVENT_SYSTEM_FOREGROUND, …, WINEVENT_OUTOFCONTEXT)` na thread com message pump. Observar inclusive o próprio app para detectar perda de foco. Ler foco inicial, monitorar término por handle de processo e reconciliar a cada 1 s e ao voltar de suspensão. Identidade de execução = HWND + PID + tempo de criação do processo. Identidade persistente = caminho canônico do executável normalizado sem distinção de caixa, ou identidade do pacote UWP resolvido. Um PID reciclado nunca herda sessão.

1. Rejeitar shell, desktop, janela própria, invisível, minimizada, cloaked, sem área cliente, tela bloqueada, processo desconhecido ou blocklist. Usar `GetForegroundWindow`, `GetWindowThreadProcessId`, `DwmGetWindowAttribute`, `MonitorFromWindow` e limites físicos com DPI por monitor. Bloqueio prevalece sobre allowlist.
2. Identificar o binário com `PROCESS_QUERY_LIMITED_INFORMATION`, `QueryFullProcessImageNameW` e tempo de criação. Revalidar ao trocar HWND. Usar catálogo local por caminho/pacote (jogos instalados reconhecidos ou confirmados antes) e allowlist para aceitar jogo em janela ou modo exclusivo, sempre sujeito ao veto anterior e à disponibilidade WGC. Identidade ilegível nunca autoriza captura.
3. Para binários inéditos, combinar geometria DWM (fullscreen, borderless ou imagem centralizada com margens simétricas, inclusive 16:9 em 32:9), estilo, atividade de áudio do processo e DLLs `d3d11.dll`, `d3d12.dll`, `vulkan-1.dll` ou `opengl32.dll`. A sondagem ToolHelp é facultativa e limitada. `ERROR_ACCESS_DENIED` e snapshot parcial significam “sem evidência”. Um jogo reconhecido continua elegível sem módulos legíveis. Nunca contornar o anti-cheat. Sinal RPC verificável só complementa a sugestão após B11.
4. Fullscreen e DLL gráfica sozinhos são comuns em Electron, CEF, Qt e WinUI. Excluir por padrão navegadores, editores, players, mensageiros e projetores de captura. Sugerir confirmação única do executável desconhecido pela bandeja, sem gravar antes da autorização. Em modo estrito aceitar somente allowlist explícita. Estabilidade mínima de 750 ms. O custo dessa decisão é perder o início do primeiro jogo desconhecido.

| Estado e evento | Ação e destino |
|---|---|
| `Disarmed → Armed` | Carregar regras e limites. Sem criação de mídia até haver alvo. |
| `Armed → Candidate → Recording(A)` | Revalidar identidade, disco, encoder, áudio e janela. Criar sessão, definir origem de tempo e aguardar primeiro IDR. |
| A perde foco ou minimiza | Invalidar geração imediatamente. Suspender imagem, áudio, thumbs e eventos. Selar o último trecho seguro e entrar em `Paused(A)`. O prazo configurável de 10 s serve só para liberar pools e encoders ociosos. |
| A retorna, mesmo após o prazo | Com o mesmo processo vivo e sem B confirmado, manter `session_id`, incrementar `run_no` e geração, exigir IDR e marcar a lacuna. Mudança de HWND requer nova validação. |
| B confirmado enquanto A existe | Drenar apenas pacotes válidos de A, fechar vozes e sessão A com motivo `switch`, depois criar B com novos relógio relativo, áudio, inicialização e cor. |
| Processo termina, bloqueio, suspensão ou fonte some | Término confirmado ou desarme fecha a sessão. Nos demais casos, cortar imediatamente e aguardar em pausa enquanto a mesma identidade permanecer viva. Revalidar ao retomar. |
| Erro de disco, device lost ou mídia protegida | Suspender entrada, emitir erro. Recriar dispositivo apenas após validar o mesmo alvo. Reiniciar em nova sessão se mudar configuração de mídia. |

Cada callback carrega `generation` e tempo de origem. Conferir geração, foco, integridade do HWND e PID antes de enviar ao encoder e antes de aceitar saída pendente. Na invalidação, descartar buffers da fronteira incerta. Nunca guardar uma imagem do desktop como substituição.

**Captura exclusiva por WGC.** `IGraphicsCaptureItemInterop::CreateForWindow` e `Direct3D11CaptureFramePool::CreateFreeThreaded` em BGRA8. Copiar apenas a área válida, devolver todos os frames, recriar pool após resize e manter saída por ajuste proporcional com barras. DXGI serve aos adaptadores e superfícies. Remover Desktop Duplication e GDI PrintWindow do produto e dos testes obrigatórios. Preservar indicadores do Windows e proteções de conteúdo. Se fullscreen exclusivo ou anti-cheat impedir a captura, mostrar “Janela indisponível”, sugerir modo sem bordas e não gravar a tela.

## 6. Relógio, vídeo e áudio

### 6.1 Uma base de tempo

Salvar na sessão `started_utc_ms`, `qpc_origin` e `qpc_frequency`. Usar aritmética inteira de 128 bits nos produtos. Converter ticks QPC absolutos em unidades de 100 ns por `ticks × 10_000_000 / frequência` e subtrair a origem convertida. WGC fornece `SystemRelativeTime` em 100 ns. Para WASAPI, a [posição QPC de GetBuffer](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/nf-audioclient-iaudiocaptureclient-getbuffer) já vem em 100 ns. Não aplicar a frequência novamente. Mapear GDI e chegada do RPC por QPC local. Usar UTC só para rótulos, ordenação entre sessões e expiração, nunca para calcular a duração de pacotes.

`timestamp_ms = floor(t_rel_100ns / 10_000)`. Todos os intervalos são semiabertos `[início,fim)` relativos à sessão, incluindo pausas. Converter pontos absolutos para vídeo em 90 kHz e áudio em 48 kHz, sem somar durações arredondadas. A precisão real fica no fMP4. Guardar duração, PTS, DTS, indicador de sync e tamanho por amostra. Sinalizar saltos, timestamps inválidos ou regressões. Fechar trecho e reiniciar no próximo IDR se não for possível manter monotonicidade. Testar alteração manual da hora, suspensão e 2 h de gravação.

### 6.2 Caminho de vídeo

1. Selecionar adaptador D3D11 por LUID e capacidade real, testar laptops híbridos. A textura própria BGRA segue para Video Processor D3D11, com escala, dimensões pares, cor SDR BT.709 e conversão NV12. Evitar cópia GPU→CPU do quadro completo.
2. `MFTEnumEx` para `MFT_CATEGORY_VIDEO_ENCODER`, NV12 → `MFVideoFormat_H264`. Priorizar [MFTs de hardware](https://learn.microsoft.com/en-us/windows/win32/medfound/hardware-mfts), inclusive NVENC quando exposto pelo driver. Validar dispositivo, amostra e saída real. Publicar nome e modo. Software AVC só por opção com perfil reduzido. HEVC fica fora do MVP, inclusive parser e migração.
3. Associar `IMFDXGIDeviceManager` via `MFT_MESSAGE_SET_D3D_MANAGER` quando suportado. Destravar `MF_TRANSFORM_ASYNC_UNLOCK` em assíncronos, negociar tipos, frame rate, bitrate, perfil e `ICodecAPI`. Preferir VBR limitado com bitrate médio e pico declarado. Se só houver CBR, medir preenchimento em menu estático e informar o consumo. Solicitar GOP fechado de até 1 s, sem B-frames, keyframe forçado perto do limite. Verificar efetivamente o bitstream, pois drivers podem ignorar opções.
4. Encapsular superfícies com `MFCreateDXGISurfaceBuffer` e `IMFSample`. Preservar PTS e duração da entrada. Reutilizar slot só após liberação pelo consumidor. Tratar `METransformNeedInput`, `METransformHaveOutput`, `MF_E_NOTACCEPTING`, `MF_E_TRANSFORM_NEED_MORE_INPUT`, mudança de formato e drain. Se houver reordenação sem DTS confiável, recusar esse perfil. MVP exige saída sem reordenação.
5. Normalizar Annex B ou fluxo com tamanhos para NALs prefixadas por 4 bytes. Extrair SPS/PPS para `avcC`, validar AVC tipo 5 e independência do GOP. Não confiar apenas na flag clean point. Alteração incompatível fecha sessão e cria novo init. Validar GOP real antes de armar.
6. Em menu estático com alvo ainda válido, usar duração variável e apenas uma atualização de manutenção por segundo para fechar GOP e manter áudio. Temporizador e `SystemRelativeTime` passam pelo mesmo sequenciador. Rejeitar frame atrasado com PTS ≤ último emitido, sem recuar o relógio. Conciliar duração pelo próximo PTS. Não repetir textura após perda de foco, resize inválido ou fechamento. Falta de progresso do encoder aciona erro com tentativas limitadas.

### 6.3 WASAPI e AAC

- Cada `AUDIOCLIENT_PROCESS_LOOPBACK_PARAMS` aceita uma raiz. Usar `ActivateAudioInterfaceAsync`, `VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK` e `PROCESS_LOOPBACK_MODE_INCLUDE_TARGET_PROCESS_TREE` uma vez por raiz distinta. Manter handler e parâmetros até conclusão. Um supervisor por fonte mantém mapa `(PID, criação) → IAudioClient + fila + resampler`. Reconciliar por notificações e a cada segundo, limitar a quatro raízes por fonte e avisar em excesso. Deduplicar descendentes antes de ativar. Misturar clientes alinhados dentro da fonte antes das três faixas. Se árvores se sobrepõem entre fontes, silenciar a ambígua.
- Quando o launcher sai, manter irmãos já identificados por histórico da árvore, criação e executável confirmado. Reconciliar processos órfãos sem anexar processos arbitrários de mesmo nome. Trocar gerações em fronteira PCM, descartar filas antigas e parar workers removidos antes de somar os novos. A saída do processo da janela do jogo segue a regra da seção 5. O áudio Discord funciona sem RPC.
- Microfone usa endpoint de captura `eCapture` escolhido, em modo compartilhado, respeitando permissão do sistema e mute. Reagir a `AUDCLNT_E_DEVICE_INVALIDATED` e troca de dispositivo. Nenhum fallback automático para o dispositivo de saída global.
- Ler pacotes por `IAudioCaptureClient` com posição do dispositivo e QPC, tratar `SILENT`, `DATA_DISCONTINUITY` e `TIMESTAMP_ERROR`, sempre liberar buffer. Converter para f32 estéreo. Usar FIFO e `SincFixedIn` por cliente para alimentar o mixer de 480 amostras a 48 kHz. Compensar `output_delay()`. Não reajustar razão pelo atraso de callback.
- Estimar taxa pela inclinação de amostras do dispositivo versus QPC válido em janela móvel de 2 s. A cada 500 ms filtrar o erro de ocupação em torno de 50 ms e aplicar controlador PI com anti-windup. Partir de ganho proporcional de 2 ppm/ms e integral de 0,2 ppm/(ms·s), limitar correção a ±300 ppm e variação a 20 ppm por atualização com rampa. Fila cheia reduz razão de saída/entrada. Congelar estimador em timestamps ruins, reiniciar em descontinuidade e sinalizar preenchimento de silêncio ou descarte necessário. Calibrar com deriva de ±150 ppm, jitter de entrega e troca de dispositivo.
- Produzir quatro entradas PCM sincronizadas. Jogo, Discord e Microfone mantêm isolamento e respeitam mutes de privacidade. Mix = soma com ganhos configuráveis e limitador de pico, compensando latência interna. Converter para PCM16 e enviar a quatro instâncias do [encoder AAC do Windows](https://learn.microsoft.com/en-us/windows/win32/medfound/aac-encoder) a 48 kHz, 2 canais, 16.000 bytes/s, payload cru, 1.024 amostras por unidade. Extrair AudioSpecificConfig para `esds`. Enumerar AAC por `MFTEnumEx(MFT_CATEGORY_AUDIO_ENCODER, …)` com `MFAudioFormat_AAC` e quatro ativações independentes.
- Encoders contínuos entre fragmentos, sem repetir priming a cada 5 s. Medir atraso inicial e padding final com impulso, registrar ajustes de apresentação e compensar no remux. Em uma pausa, drenar apenas o tempo válido e iniciar outra sequência. Se uma entrada faltar, manter sua trilha silenciosa com indicação na UI. Se faltar um encoder AAC, informar que o perfil de exportação dupla está indisponível antes de armar. Nunca prometer mixagem posterior gratuita.
- Meta de homologação local com flash e impulso em cada fonte: erro A/V absoluto p95 ≤ 50 ms no início e ao fim de 2 h. Medir também isolamento com tons distintos, deriva e acionamento de mute. A latência do Discord é medida separadamente.

## 7. Índice SQLite e buffer circular

### 7.1 Organização e esquema v1

Em `%LOCALAPPDATA%\Izanagi\` ficam `index.sqlite3`, configuração não secreta e logs rotativos sem dados de voz. Cada raiz local escolhida recebe um subdiretório gerenciado `IzanagiBuffer/<uuid>/` com marcador de propriedade. Por sessão, `<session_id>/init.mp4`, `<seq>.m4s` e `thumbs/<seq>-<pts>.jpg`. Caminhos no índice relativos à raiz da sessão. Manter a associação ao volume original ao mover a configuração. Exports ficam em diretório independente e sobrevivem à FIFO. Não aceitar raiz de exportação dentro do buffer, caminho remoto, travessia, junction ou reparse point que escape da raiz.

Em cada conexão configurar `foreign_keys=ON` e `busy_timeout=5000`. Escritor em WAL com `synchronous=NORMAL`. Publicar metadados por fragmento, agregar progresso HTTP a cada 8 MiB ou 5 s, persistir transições críticas imediatamente. Checkpoint PASSIVE fora do caminho de captura, monitorar WAL, fila e p95 de flush. Em queda de energia o WAL pode perder commits recentes, inclusive reservas. Não equiparar essa política à durabilidade de FULL. Reconciliar na abertura com a evidência gravada no arquivo. SQL inicial executável:

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
BEGIN IMMEDIATE;

CREATE TABLE games (
  game_id INTEGER PRIMARY KEY,
  exe_key TEXT NOT NULL UNIQUE,
  display_name TEXT NOT NULL,
  color_rgb INTEGER NOT NULL CHECK(color_rgb BETWEEN 0 AND 16777215)
);
CREATE TABLE sessions (
  session_id INTEGER PRIMARY KEY AUTOINCREMENT,
  game_id INTEGER NOT NULL REFERENCES games(game_id),
  root_path TEXT NOT NULL,
  init_path TEXT NOT NULL,
  init_bytes INTEGER NOT NULL DEFAULT 0 CHECK(init_bytes >= 0),
  started_utc_ms INTEGER NOT NULL,
  ended_utc_ms INTEGER,
  qpc_origin INTEGER NOT NULL,
  qpc_frequency INTEGER NOT NULL CHECK(qpc_frequency > 0),
  state TEXT NOT NULL CHECK(state IN ('recording','paused','closed','interrupted')),
  end_reason TEXT,
  codec TEXT NOT NULL CHECK(codec = 'avc1'),
  width INTEGER NOT NULL CHECK(width > 0 AND width % 2 = 0),
  height INTEGER NOT NULL CHECK(height > 0 AND height % 2 = 0),
  config_hash TEXT NOT NULL,
  UNIQUE(root_path,init_path)
);
CREATE UNIQUE INDEX one_active ON sessions((1))
  WHERE state IN ('recording','paused');
CREATE INDEX sessions_time ON sessions(started_utc_ms,session_id);
CREATE INDEX sessions_game ON sessions(game_id,started_utc_ms);

CREATE TABLE segments (
  segment_id INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id INTEGER NOT NULL REFERENCES sessions ON DELETE CASCADE,
  seq INTEGER NOT NULL CHECK(seq >= 0),
  run_no INTEGER NOT NULL CHECK(run_no >= 0),
  break_reason TEXT NOT NULL DEFAULT 'initial' CHECK(break_reason IN ('initial','focus','loss','device')),
  start_ms INTEGER NOT NULL CHECK(start_ms >= 0),
  end_ms INTEGER NOT NULL CHECK(end_ms > start_ms),
  start_utc_ms INTEGER NOT NULL,
  end_utc_ms INTEGER NOT NULL CHECK(end_utc_ms > start_utc_ms),
  rel_path TEXT NOT NULL,
  size_bytes INTEGER NOT NULL CHECK(size_bytes >= 0),
  checksum TEXT,
  source_mask INTEGER NOT NULL CHECK(source_mask BETWEEN 0 AND 7),
  audio_trim_json TEXT,
  metadata_version INTEGER NOT NULL DEFAULT 0,
  voice_status TEXT NOT NULL DEFAULT 'off' CHECK(voice_status IN ('off','ok','gap')),
  state TEXT NOT NULL CHECK(state IN ('writing','ready','deleting','lost')),
  CHECK(state <> 'ready' OR (size_bytes > 0 AND checksum IS NOT NULL
    AND metadata_version = 1 AND audio_trim_json IS NOT NULL AND audio_trim_json <> '{}')),
  UNIQUE(session_id,seq),
  UNIQUE(session_id,rel_path),
  UNIQUE(session_id,segment_id)
);
CREATE INDEX seg_range ON segments(session_id,start_ms,end_ms);
CREATE INDEX seg_fifo ON segments(state,end_utc_ms,segment_id);
CREATE INDEX seg_utc ON segments(state,start_utc_ms,segment_id,end_utc_ms);

CREATE TABLE discord_voice_events (
  event_id INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id INTEGER NOT NULL REFERENCES sessions ON DELETE CASCADE,
  segment_id INTEGER NOT NULL,
  channel_id TEXT NOT NULL,
  user_id TEXT NOT NULL,
  username TEXT,
  avatar_ref TEXT,
  timestamp_ms INTEGER NOT NULL CHECK(timestamp_ms >= 0),
  kind TEXT NOT NULL CHECK(kind IN ('start','stop')),
  synthetic INTEGER NOT NULL DEFAULT 0 CHECK(synthetic IN (0,1)),
  FOREIGN KEY(session_id,segment_id)
    REFERENCES segments(session_id,segment_id) ON DELETE CASCADE
);
CREATE INDEX voice_time ON discord_voice_events(session_id,timestamp_ms,event_id);
CREATE INDEX voice_user ON discord_voice_events(session_id,user_id,timestamp_ms);
CREATE INDEX voice_seg ON discord_voice_events(segment_id);
CREATE TABLE thumbnails (
  thumbnail_id INTEGER PRIMARY KEY,
  segment_id INTEGER NOT NULL REFERENCES segments ON DELETE CASCADE,
  timestamp_ms INTEGER NOT NULL CHECK(timestamp_ms >= 0),
  rel_path TEXT NOT NULL,
  size_bytes INTEGER NOT NULL CHECK(size_bytes > 0),
  width INTEGER NOT NULL DEFAULT 160 CHECK(width > 0),
  height INTEGER NOT NULL DEFAULT 90 CHECK(height > 0),
  UNIQUE(segment_id,timestamp_ms)
);

CREATE TABLE exports (
  export_id INTEGER PRIMARY KEY AUTOINCREMENT,
  request_key TEXT NOT NULL UNIQUE,
  session_id INTEGER REFERENCES sessions ON DELETE SET NULL,
  game_name TEXT NOT NULL,
  in_ms INTEGER NOT NULL CHECK(in_ms >= 0),
  out_ms INTEGER NOT NULL CHECK(out_ms > in_ms),
  actual_in_ms INTEGER,
  actual_out_ms INTEGER,
  mode TEXT NOT NULL CHECK(mode IN ('mixed','editing')),
  local_path TEXT NOT NULL UNIQUE,
  state TEXT NOT NULL CHECK(state IN
    ('planning','queued','remuxing','local_ready','failed','cancelled')),
  plan_id TEXT UNIQUE,
  expires_utc_ms INTEGER,
  upload_state TEXT NOT NULL DEFAULT 'off' CHECK(upload_state IN
    ('off','pending','uploading','sharing','shared','private','retry','auth','cancelled')),
  account_key TEXT,
  folder_id TEXT,
  drive_file_id TEXT,
  web_view_link TEXT,
  local_size_bytes INTEGER CHECK(local_size_bytes > 0),
  local_checksum TEXT,
  uploaded_bytes INTEGER NOT NULL DEFAULT 0 CHECK(uploaded_bytes >= 0),
  attempts INTEGER NOT NULL DEFAULT 0 CHECK(attempts >= 0),
  retry_utc_ms INTEGER,
  error_code TEXT,
  created_utc_ms INTEGER NOT NULL,
  updated_utc_ms INTEGER NOT NULL,
  CHECK((actual_in_ms IS NULL AND actual_out_ms IS NULL) OR
    (actual_in_ms IS NOT NULL AND actual_out_ms IS NOT NULL AND
     actual_in_ms >= 0 AND actual_out_ms > actual_in_ms)),
  CHECK(state <> 'planning' OR (plan_id IS NOT NULL AND expires_utc_ms IS NOT NULL)),
  CHECK(upload_state <> 'shared' OR
    (drive_file_id IS NOT NULL AND web_view_link IS NOT NULL))
);
CREATE INDEX export_queue ON exports(upload_state,retry_utc_ms);
CREATE INDEX exports_session ON exports(session_id);
CREATE INDEX plans_expiry ON exports(state,expires_utc_ms);
CREATE TABLE export_segments (
  export_id INTEGER NOT NULL REFERENCES exports ON DELETE CASCADE,
  segment_id INTEGER NOT NULL REFERENCES segments ON DELETE RESTRICT,
  PRIMARY KEY(export_id,segment_id)
);
CREATE INDEX pinned ON export_segments(segment_id);
CREATE TRIGGER release_terminal_pins AFTER UPDATE OF state ON exports
WHEN NEW.state IN ('local_ready','failed','cancelled')
BEGIN
  DELETE FROM export_segments WHERE export_id = NEW.export_id;
END;
CREATE TRIGGER validate_pin BEFORE INSERT ON export_segments
WHEN NOT EXISTS (
  SELECT 1 FROM exports e JOIN segments s ON e.session_id = s.session_id
  WHERE e.export_id = NEW.export_id AND s.segment_id = NEW.segment_id
    AND e.state IN ('planning','queued','remuxing') AND s.state = 'ready'
)
BEGIN
  SELECT RAISE(ABORT,'invalid pin');
END;
CREATE TRIGGER immutable_pin BEFORE UPDATE ON export_segments
BEGIN
  SELECT RAISE(ABORT,'replace pin transactionally');
END;
CREATE TABLE drive_folders (
  account_key TEXT NOT NULL,
  parent_id TEXT NOT NULL,
  folder_name TEXT NOT NULL,
  folder_id TEXT NOT NULL,
  checked_utc_ms INTEGER NOT NULL,
  PRIMARY KEY(account_key,parent_id,folder_name)
);
PRAGMA user_version = 1;
COMMIT;
```

`run_no` muda a cada descontinuidade. `source_mask` usa bits 1, 2 e 4 para Jogo, Discord e Microfone disponíveis. `audio_trim_json` guarda amostras iniciais e finais a ocultar por trilha na fronteira de um trecho. `config_hash` identifica configuração de codec, resolução, escalas e descritores de áudio. `start_utc_ms` e `end_utc_ms` derivam da origem UTC mais tempo relativo. Validar em transação ordem, ausência de sobreposições e correspondência de eventos e miniaturas ao intervalo. IDs Discord são texto para preservar snowflakes. O índice não contém tokens, segredos nem URLs de retomada. Consultar a janela por `state='ready' AND start_utc_ms < :fim AND end_utc_ms > :inicio` com cursor em `(start_utc_ms,segment_id)`. A tabela de voz e as colunas de upload são estruturas inertes sem as extensões habilitadas. O campo `break_reason` indica a causa da entrada no trecho (inicial, foco, perda ou dispositivo). Perda sem reconciliação da voz deve ser sinalizada separadamente por `voice_status`. Para procurar dados em torno do cursor, jamais tomar a ordem de retorno das trilhas do player como identidade.

### 7.2 Publicação e recuperação

1. Validar marcador, volume, espaço e permissão de criação, flush e rename. Publicar init com temporário e `sync_all` no mesmo volume. Reservar `seq` crescente e linha `writing` com intervalo provisório, versão 0 e trim nulo. Leitores só enxergam `ready`. Nenhum ID de segmento é atribuído a falas pela mera hora de chegada.
2. Determinar a fronteira real pelas amostras de vídeo e pelo avanço das quatro filas AAC. Construir `.m4s.part` exclusivo com `moof`, `mdat` e caixa privada `uuid` versionada que identifica sessão, sequência, trecho, hash de configuração, tempos reais, causa da descontinuidade, máscara de fontes e trims das quatro faixas. Incluir digest SHA-256 das caixas de mídia e campos canônicos. Não incluir dados pessoais ou voz nessa caixa e removê-la na exportação. Verificar offsets, primeira amostra IDR, limites, duração e valores de trim. Aplicar `sync_all` e fechar.
3. Em transação de preparação, manter `writing`, gravar versão 1, intervalo real, tamanho, SHA-256 do arquivo, máscara e trims completos e anexar o lote de eventos já repartido. Validar quatro entradas explícitas, inclusive zeros. Publicar por rename sem sobrescrever no mesmo volume. Em transação curta passar para `ready`, adicionar os JPEGs disponíveis, reservar para `SaveLast` pendente e só então notificar. JPEG usa escrita temporária, fechamento e rename sem `sync_all`. Falha ou perda de JPEG é tolerável.
4. Antes de armar, abrir WAL sob exclusividade e executar `quick_check`. Volume desconectado fica offline. Para `writing` com final ou temporário completo, conferir mídia, caixa privada, digest e metadados de preparação. Se a preparação não sobreviveu, só reconstruir metadados completos com caixa íntegra e sessão/init inequívocos. Voz perdida vira lacuna explícita. Se faltar prova de máscara, trims ou intervalo, marcar `lost` e quarentenar. Nunca promover com valores presumidos. Arquivo sem sessão reconhecida fica isolado. Se pronto e válido, terminar o rename se necessário e concluir a publicação uma única vez.
5. Reconciliar `ready` ausente ou inválido em volume montado, falhar jobs afetados, finalizar `deleting`, limpar temporários inequivocamente incompletos e JPEGs sem índice. Banco corrompido é preservado. Encerrar sessões abertas como `interrupted` no último ponto válido. Cancelar planos antigos, verificar reservas, MP4 final e jobs pendentes. Retomar remux se a origem ainda estiver íntegra. Repetir recuperação deve produzir o mesmo estado.
6. O fMP4 mantém um init por sessão e permite indexar cinco faixas sem redetectar timestamps como num fluxo TS. O custo é não aproveitar uma cauda incompleta. Com disco saudável, um crash do processo pode perder o fragmento aberto (até 6 s) mais a latência em fila, que deve ser medida. Em queda de energia não garantir essa janela por causa de WAL NORMAL, cache e ordenação de gravações. Testar falhas após cada etapa, inclusive entre rename e publicação.

### 7.3 Orçamento e FIFO

A tela mostra duração desejada, consumo previsto, teto, livre no volume e duração efetiva estimada. Usar GB decimal, converter para bytes inteiros com verificação de overflow. Incluir os quatro fluxos AAC, miniaturas e margem de contêiner, substituindo a projeção por média medida quando disponível.

```text
bytes/s = (video_bps + soma_aac_bps) / 8 × 1,02 + jpeg_medio_bytes / intervalo_s
estimativa_GB = bytes/s × retencao_s / 1_000_000_000
orcamento = max(0, min(teto_bytes, bytes_geridos + livre_bytes - reserva_bytes))
duracao_efetiva_s = min(retencao_s, orcamento / bytes/s)
```

Exemplo com 12 Mbit/s + 4 × 128 kbit/s e JPEG de 8.000 bytes a cada 2 s resulta em 1.599.280 bytes/s, aproximadamente **11,51 GB em 2 h**. A estimativa não impõe limite ao VBR. Mostrar separadamente espaço para exports, banco e WAL. Contabilizar init, mídia, JPEG, temporários e reservas do buffer, inclusive em exclusão ainda não concluída.

- Reter as últimas N horas de tempo corrido, inclusive quando o jogo está parado. Executar manutenção no início, a cada 30 s, antes de reservar espaço e após cada commit. Em salto grande de UTC, suspender a expiração por tempo até validar a hora. A proteção de bytes continua ativa.
- Expirar fragmentos inteiros com fim anterior ou igual ao corte. Enquanto `uso + próxima_reserva > teto` **ou** `livre - próxima_reserva < piso_livre`, selecionar o `ready` mais antigo sem reserva, por `end_utc_ms,segment_id`. Reservar antes de gravar, conferir por bloco e limitar fragmento a 32 MiB no perfil inicial. Se uma previsão estourar, tentar ampliar dentro da cota ou abortar a escrita. Limitar bitrate e intervalo conforme o orçamento. Não supor controle sobre escritas de outros programas.
- Em `BEGIN IMMEDIATE`, expirar planos vencidos, testar ausência em `export_segments` e marcar `deleting`. Depois excluir os arquivos e remover a linha com filhos. O daemon é o único leitor de JPEG, fecha o arquivo após copiar bytes em memória e recusa novas leituras de `deleting`. Repetir com espera limitada em `ERROR_SHARING_VIOLATION` ou `ERROR_DIR_NOT_EMPTY`, inclusive diretórios vazios órfãos na abertura. Não remover arquivos desconhecidos. Remover init e sessão fechada somente sem mídia nem reserva. Manter a sessão pausada enquanto o processo existir. Controle global de bytes e piso livre por volume.
- Se tudo estiver reservado ou a pasta sumir, pausar com `StoragePressure`, avisar na bandeja e retomar somente com margem para um fragmento. Nunca apagar exports, jogos ou arquivos alheios. Upload usa o MP4 pronto e não mantém o buffer preso.

## 8. Fragmentação e exportação sem recodificação

**Layout de sessão.** `init.mp4` contém `ftyp`, `moov`, cinco `trak` com tabelas iniciais vazias e `mvex/trex`. IDs estáveis 1 = vídeo, 2 = Jogo, 3 = Discord, 4 = Microfone, 5 = Mix. Cada `.m4s` contém `moof/mfhd`, um `traf` por trilha com `tfhd`, `tfdt` v1 e `trun`, seguido de `mdat`. Usar offsets relativos ao moof, durações, tamanhos e flags explícitos, timestamps absolutos da sessão e sequência crescente. Validar limites de cada caixa e amostra com aritmética verificada.

**Rotação.** Iniciar com IDR e fechar antes do primeiro IDR confirmado a partir de 5 s. Pedir keyframe com antecedência, sem depender da aceitação do pedido. Ao atingir 6 s, selar o prefixo decodificável sem exigir IDR final. A próxima sequência aguarda novo IDR, sinaliza eventual lacuna e tenta reconfigurar apenas uma vez antes de suspender com diagnóstico. Atribuir cada AAC por PTS inicial a exatamente um fragmento. Reservar vizinho para cobertura na borda. Se já expirou, informar lacuna de até uma unidade.

**SaveLast.** O ator fixa `t_click` em QPC, cria job idempotente, reserva segmentos prontos e registra interesse na cauda antes de executar FIFO. Enquanto aguarda a cauda, bloquear o início do remux. Não exigir um keyframe no fim do clipe. Ao receber amostras válidas até o clique em todas as trilhas, copiar o prefixo comprimido do fragmento ativo em snapshot temporário privado do job, limitado a 32 MiB, com o IDR inicial e seus trims. Usar blocos referenciados, sem copiar toda a fila em RAM. Serializar a escolha entre snapshot e pin do segmento publicado para não duplicar amostras. Cobrar espaço na reserva de saída. Se fila ou disco não avançar em 2 s, avisar “Finalizando trecho” e aguardar a rotação normal até o limite de 6 s mais 2 s de drenagem. Em falha, oferecer explicitamente a versão parcial com fim real ou cancelar. Não indicar sucesso truncado. Após crash, revalidar snapshot por job antes de continuar. Se indisponível, falhar com motivo. Liberar temporário em todos os estados terminais.

### 8.1 Algoritmo de remux

1. `PlanExport` recebe também `request_key`. Dentro de `BEGIN IMMEDIATE` validar sessão e `0 ≤ in < out`, reservar nome de saída, criar `exports(state='planning',plan_id,expires_utc_ms)` com TTL de 60 s e inserir pins de todos os segmentos necessários, inclusive vizinhos de áudio e IDR, antes de abrir arquivos. Máximo de um plano por UI. Se a FIFO já venceu, devolver `Expired` sem plano parcial. Ler índices fora da transação. Cancelar plano se o cálculo falhar.
   - Aceitar vários `run_no` do mesmo jogo e sessão com configuração idêntica e retomada por IDR, somente quando a lacuna for pausa deliberada. Registrar `break_reason` no primeiro segmento do novo trecho. Mostrar a duração excluída e pedir confirmação para juntar as partes. Compactar tempo por soma das durações úteis anteriores em todas as trilhas. Aplicar trims por trecho e edits por faixa para preservar o alinhamento sem re-encode. Para perda de dados, origem incompatível ou mudança de jogo, oferecer dividir em arquivos. Nunca concatenar bytes de MP4.
2. Ler índices `trun` dos fragmentos sobrepostos e vizinhos necessários. Ajustar início ao IDR anterior ou igual, dentro do trecho. Ajustar fim à fronteira de amostra de vídeo que cobre o fim escolhido. Mostrar seleção solicitada e real **antes** de confirmar, incluindo material adicional. Se o primeiro IDR necessário expirou, exigir nova seleção. Corte em qualquer quadro sem pré-roll visível não é garantido por cópia de pacotes.
3. `Export` verifica primeiro idempotência e depois dono, TTL, chave, parâmetros e pins sob `BEGIN IMMEDIATE`. Converter `planning → queued` mantendo as mesmas referências sem intervalo livre. Garantir espaço de saída. Prazo monotônico enquanto vivo, expiração também em timer de 1 s e antes de FIFO. `ReleasePlan`, desconexão ou expiração cancela o plano, com nova chave necessária para replanejar. Job já confirmado continua sem UI. Estados terminais liberam pins pelo trigger. Proibir reabrir job local terminal. Upload tem ciclo independente.
4. **Exportar Clipe** e envio opcional usam 1 e 5. **Exportar para Edição** usa 1, 2, 3 e 4, idioma `und`, nomes Jogo, Discord e Microfone. Em ambos fixar `tkhd.flags=0x000003` (enabled e in_movie) e `alternate_group=0` nas trilhas incluídas. Não estabelecer preferência exclusiva de áudio na edição. Players podem combinar ou selecionar apenas uma faixa. Usar Mix para reprodução comum. Não transportar identificação RPC ou caixas privadas ao MP4.
5. Selecionar pacotes AAC que intersectam o tempo efetivo, preservar blocos inteiros de 1.024 amostras e compensar início e fim com `edts/elst` e offsets de track. Usar uma origem comum, reescrever DTS/PTS com escalas próprias e manter sincronismo quando a primeira unidade começa antes ou depois do zero. Não zerar cada trilha independentemente. Tolerância em player que ignora listas de edição é medida e informada. Em `elst` v1 usar duração em escala do filme, `media_time` em escala da faixa, taxa 1.0 e `-1` apenas para intervalo vazio real. Verificar que o editor preserva múltiplas entradas. Caso contrário, oferecer arquivos separados por trecho em vez de perder sincronia.
6. Escrever MP4 convencional com `ftyp`, `moov` inicial e `mdat` intercalado. Primeira passagem calcula duração, `stsd/stts/stss/stsc/stsz/co64`, offsets e edits. Segunda passagem copia payloads por blocos de até 1 MiB. Usar índice temporário em disco se tabelas ultrapassarem 8 MiB. Suportar tamanho de caixa e offsets de 64 bits. Sem decodificação, mixer ou nova instância de encoder.
7. Validar trilhas, primeira amostra, monotonicidade, duração, tamanho e leitura do arquivo `.part`. Sincronizar, renomear no destino sem sobrescrever, marcar `local_ready` e liberar reservas em transação. Em cancelamento ou erro tratado, limpar temporário e liberar reservas. Se o Drive falhar, manter o resultado local. Um retry após crash verifica o destino antes de escrever novamente.

**Exemplo de aceite.** Em 60 fps constantes, com IDR a cada segundo, uma seleção de 12,500 s a 30,200 s começa efetivamente em 12,000 s e termina em 30,200 s. O arquivo mixado contém 1 vídeo + 1 AAC e o de edição contém 1 vídeo + 3 AAC. Comparar hashes das unidades de mídia selecionadas com os payloads do arquivo final e verificar zero chamadas ao encoder no job. Alterar ganhos depois da gravação exige processar áudio e fica fora do modo rápido.

## 9. Discord local e autoria da fala · extensão B11

**Configuração e acesso.** Campo próprio para Discord Client ID, botão Conectar, status de autorização e opção de apagar histórico de voz. Seguir o [protocolo RPC oficial](https://docs.discord.com/developers/topics/rpc). O Client ID permite o handshake, mas sozinho não concede leitura de canais. Aplicações em desenvolvimento podem estar limitadas aos testadores autorizados. Tratar aprovação e escopos como dependências externas verificáveis em B11.

1. Abrir `\\.\pipe\discord-ipc-0` no usuário atual. Se ausente, tentar índices 1 a 9. Quadros com opcode e tamanho `u32` little-endian, JSON UTF-8 limitado, nonce por pedido, timeout, PING/PONG, CLOSE e reconexão com espera exponencial de 1 a 60 s e jitter. Enviar handshake opcode 0 com `{"v":1,"client_id":"…"}` e aguardar `READY`.
2. Usar `AUTHORIZE` somente por ação do usuário com `rpc`, `rpc.voice.read` e `identify` se necessário. A [lista de escopos Discord](https://docs.discord.com/developers/topics/oauth2) restringe `rpc.voice.read` a parceiros aprovados. Ser testador ou dono do Client ID não garante essa permissão. Confirmar concessões, `GET_SELECTED_VOICE_CHANNEL` e respostas de cada assinatura. Trocar código em `https://discord.com/api/oauth2/token` via formulário com credencial do próprio cliente quando requerida. Executar `AUTHENTICATE` a cada nova conexão com token válido. Guardar credenciais, access token, validade e refresh token em entradas separadas do Credential Manager por aplicação e usuário. Renovar antes do vencimento via `grant_type=refresh_token` sob exclusão mútua e persistir rotação. Em revogação limpar cofre, pedir reconexão manual sem popup em loop. Desconectar revoga quando possível e limpa todas as entradas. Sem escopo, deixar voz indisponível e preservar WASAPI.
3. Assinar `VOICE_CHANNEL_SELECT`, consultar `GET_SELECTED_VOICE_CHANNEL` e obter participantes e atualizações `VOICE_STATE_CREATE/UPDATE/DELETE`. Cancelar inscrições antigas ao mudar de canal. Assinar `SPEAKING_START` e `SPEAKING_STOP` com `args.channel_id` e confirmar respostas. Resolver `user_id` por cache do canal para `username` e hash de avatar. O evento de fala pode trazer só o ID. Usar rótulo provisório até resolver e iniciais se não houver imagem local.
4. Carimbar chegada antes de enfileirar. Acumular por sessão, canal, geração, usuário, QPC e ordem, sem `segment_id`, até conhecer a fronteira real do MFT. Limitar a 4.096 eventos por fragmento. Em excesso, marcar lacuna de voz sem bloquear vídeo. O ator serializa o corte e a chegada com marcador de fim da fila. Eventos exatamente na fronteira pertencem ao próximo intervalo. Só preencher a FK no lote de preparação de 7.2. Deduplicar por estado do usuário e permitir falas simultâneas. Mostrar atividade por interseção com cada segundo e “Você” pelo ID autenticado.
5. Dividir uma fala longa nas bordas de segmentos com stop e start sintéticos em timestamps coincidentes. Vincular o stop de fechamento ao segmento anterior e o start ao próximo. Ao apagar o primeiro, o restante continua interpretável. Unificar visualmente pares contíguos. Em pausa, saída, crash, troca de canal ou desconexão, fechar falas abertas no último tempo válido com `synthetic=1`, sinalizar intervalo desconhecido e reassinar ao voltar. Não reconstruir falas perdidas por adivinhação.

O Discord fornece atividade detectada pelo cliente, sem relógio de gravação compartilhado. A timeline indica o instante observado e permite compensação manual de latência em ms na visualização, preservando o carimbo original. Não há garantia de precisão acústica por pessoa. A faixa Discord é o som do aplicativo, inclusive possíveis notificações, e não uma faixa de áudio por participante. Desativar o RPC não afeta a captura WASAPI.

## 10. Experiência nativa

- **Configurações.** Pasta, retenção, teto GB, piso livre, bitrate, resolução, fps, codec AVC e capacidade de hardware. Prévia do custo atualizada durante a edição. Regras por executável, prazo para liberar recursos em pausa, atalhos, fontes de áudio, mute e ganhos. Somente nas extensões, separar painéis de Discord e Google, com teste de conexão, privacidade, erros e desconexão.
- **Histórico contínuo.** Eixo horizontal de tempo real, zoom, pan, marcador, seleção por duas alças e teclado. Mostrar blocos por sessão, separador e nome nas trocas de jogo, pausas hachuradas e trecho ainda não confirmado indisponível para corte. Atribuir cor determinística por `exe_key` com resolução de colisões na paleta e gravar em `games`. Preservar cor em reaberturas e diferenciar por rótulo e padrão além da cor. Exibir linhas por pessoa, incluindo falas sobrepostas, origem incerta e ausência de RPC.
- **Hover Frame Preview.** A cada 2 s reduzir na GPU para 160×90 e copiar para um dos dois slots STAGING. Só o dono do contexto imediato D3D11 chama `CopyResource` e, em tick posterior, `Map(READ, D3D11_MAP_FLAG_DO_NOT_WAIT)` no slot anterior. Em `DXGI_ERROR_WAS_STILL_DRAWING` adiar, sem flush, espera ativa ou fila crescente. Pular amostra se ambos ocupados. Copiar linhas respeitando `RowPitch`, fazer `Unmap` antes de entregar bytes ao worker JPEG. Associar PTS e geração originais. Persistir sem flush individual.
- Pré-carregar apenas a área visível via `ListThumbnails` e `PreviewBatch`, cancelar pedidos antigos e limitar LRU da UI a 128 texturas. Em remoção ou cache frio, exibir placeholder. Meta p95 ≤ 50 ms com cache quente. Sem decoder de vídeo no hover. Mostrar o horário real da miniatura mais próxima e a distância do cursor. Com espaçamento regular de 2 s, o erro interior chega a 1 s e pode aumentar em falhas. Excluir geração por quadro do MVP.
- **Split button.** Principal **Exportar Clipe**. Seta com **Exportar para Edição** e, somente após B13 com a extensão ativa, **Exportar e Enviar para o Drive**. Mostrar trilhas, tempos efetivos, tamanho, alvo, visibilidade e estado da tarefa. Com auto-upload ativado para clipes mixados, indicar destino também na ação principal. Edição permanece local. Seleção inválida desabilita a ação com motivo. Link e tentativa de cópia ficam disponíveis no histórico mesmo com GUI fechada.

## 11. Google Drive API v3 · extensão B12–B13

O usuário configura Client ID e campo protegido para `client_secret` **de aplicativo Desktop** do próprio projeto Google Cloud com Drive API ativada, pasta raiz (padrão `GameClips`), subpastas por jogo e envio automático de clipes mixados. O destino padrão é Meu Drive. Auto-upload desligado na instalação. Explicar que qualquer pessoa com o link poderá ver e repassar o clipe, inclusive áudio. Ao habilitar a automação, obter consentimento para esse comportamento e para a cópia do link. O comando explícito de envio funciona mesmo com automação desligada. Nunca publicar automaticamente o buffer, as faixas de edição, o índice ou as miniaturas.

### 11.1 Autorização local

1. Seguir [OAuth 2.0 para aplicativos desktop](https://developers.google.com/identity/protocols/oauth2/native-app). Usar navegador do sistema, authorization code + PKCE S256, verifier aleatório por tentativa e `state` imprevisível de uso único. Escutar em `127.0.0.1` com porta efêmera e redirect exato `http://127.0.0.1:<porta>/`. Limitar método, host, origem de rede, tempo e tamanho do callback. Não registrar query, códigos ou tokens. Fechar listener após resposta válida, cancelamento ou 3 min.
2. Abrir `https://accounts.google.com/o/oauth2/v2/auth` com `client_id`, `redirect_uri`, `response_type=code`, `state`, `code_challenge`, `code_challenge_method=S256`, `access_type=offline` e [escopo mínimo](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) `https://www.googleapis.com/auth/drive.file`. Solicitar novo consentimento somente quando necessário. Tratar recusa sem alterar o arquivo local.
3. Validar `state` e trocar código via POST form em `https://oauth2.googleapis.com/token` com `grant_type=authorization_code`, `code`, `code_verifier`, mesmo redirect e Client ID. Na configuração Desktop do usuário, exigir suporte a `client_secret`, importar o valor do cliente quando fornecido e usá-lo também em refresh. Guardá-lo apenas no Credential Manager. A [tabela oficial do fluxo Desktop](https://developers.google.com/identity/protocols/oauth2/native-app) lista esse parâmetro como opcional. Se o cliente exigir segredo e ele faltar, interromper com orientação de configuração, sem retentativas automáticas. PKCE continua obrigatório no Izanagi. Nunca embutir segredo privado compartilhado no executável.
4. Identificar a conexão por cliente e conta, por exemplo `about.get(fields=user(permissionId))`. Armazenar refresh token em Windows Credential Manager com `CredWriteW` e `CRED_TYPE_GENERIC`, alvo `Izanagi/Google/<client>/<account>`, persistência local do usuário. Access token em memória até expirar. Renovar com `grant_type=refresh_token` sob exclusão mútua, conservar refresh anterior se não houver substituto. Em `invalid_grant`, suspender fila da conta e pedir reconexão. Na desconexão, revogar quando possível, chamar `CredDeleteW`, limpar cache e bloquear reenvio em conta diferente. Não salvar segredos em SQLite, arquivo de config, logs ou mensagens da UI. Para aplicativo externo com publicação “Testing” e `drive.file`, avisar que o [refresh token expira em sete dias](https://developers.google.com/identity/protocols/oauth2).

### 11.2 Criar e reutilizar a pasta

Implementar `ensure_folder(account_key,parent_id,name) -> folder_id` serializado por chave. Normalizar o nome, remover caracteres de controle e separadores, usar valor estável em caso de nome vazio e diferenciar jogos homônimos. Primeiro resolver `("root","GameClips")` ou a pasta configurada. Se habilitado, repetir com `(folder_id_raiz,nome_do_jogo)`. A [pasta do Drive](https://developers.google.com/workspace/drive/api/guides/folder) é um recurso `files`.

1. Consultar `drive_folders` por cliente, conta, pai e nome, evitando nova busca por nome. Antes de iniciar ou reiniciar cada upload, verificar a cadeia de pastas dedicada com `files.get(fields=id,name,parents,mimeType,trashed,capabilities(canAddChildren))`. Exigir pasta esperada, `trashed=false` e gravação permitida. Invalidar cache e descendentes após remoção, mudança do pai ou lixeira. Revalidar arquivo e pai após upload antes da publicação para detectar mudança concorrente.
2. Em cache miss, chamar `files.list` com `spaces=drive` e filtro abaixo. Escapar apóstrofo e barra invertida em literais e codificar parâmetros de URL. Paginar por `nextPageToken`. Restringir a itens que o escopo autoriza.

   ```text
   trashed = false and mimeType = 'application/vnd.google-apps.folder'
   and '<parent_id>' in parents and name = '<nome>'
   ```
3. Se houver uma candidata gravável, reutilizar e cachear. Em duplicidade, preferir ID já conhecido e marcador do Izanagi em `appProperties`. Se ainda ambíguo, pedir seleção. `drive.file` não permite descobrir toda pasta preexistente do usuário. Informar essa limitação e permitir criar uma pasta dedicada autorizada. Evitar usar uma pasta compartilhada sem confirmação dos acessos herdados.
4. Sem candidata acessível, `POST /drive/v3/files?fields=id` com `{"name":"GameClips","mimeType":"application/vnd.google-apps.folder","parents":["root"],"appProperties":{"app":"izanagi"}}`, substituindo pai e nome conforme o nível. Persistir ID retornado em transação. Em timeout, reconciliar antes de criar novamente. Se destino sumir, resolver novamente uma vez. Se bloqueado, suspender e avisar. Nunca enviar o MP4 solto à raiz.

### 11.3 Upload, publicação e recuperação

- Quando `state=local_ready` e autorizado, persistir `pending` com conta, destino e tamanho esperado em metadados do job. Reservar `drive_file_id` por [files.generateIds](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/generateIds) antes de criar o MP4 remoto. Usar nome com jogo, data e identificador da exportação. Validar arquivo local antes de retomar.
- Via `reqwest`, iniciar [upload retomável](https://developers.google.com/workspace/drive/api/guides/manage-uploads) com `POST https://www.googleapis.com/upload/drive/v3/files?uploadType=resumable&fields=id,size,webViewLink`, Bearer, `X-Upload-Content-Type: video/mp4`, comprimento e JSON com `id`, `name`, `parents:[folder_id]` e `appProperties.izanagi_export_id`. Guardar URI de `Location` como dado sensível no cofre por job, nunca em logs. Validar HTTPS e destino Google antes de transmitir. Evitar seguir redirects com credenciais para terceiros.
- Enviar `PUT` em blocos de 4 MiB (múltiplos de 256 KiB exceto último), com `Content-Length` e `Content-Range: bytes início-fim/total`. Em 308, ler `Range`. Após queda, consultar por PUT vazio e `Content-Range: bytes */total`. Sessão expirada ou HTTP 409 exige consultar o ID reservado com `files.get`, conferir `appProperties`, tamanho, pasta e integridade do conteúdo. Se corresponder, concluir sem duplicar. Se o estado for incerto por permissão ou timeout, parar para reconciliação. Com ausência confirmada e ID inutilizável, descartar URI, gerar novo ID uma única vez, persistir, revalidar pasta e reiniciar do zero. Nunca sobrescrever item divergente.
- 401 permite uma renovação e repetição. 429, 5xx e limites transitórios usam espera exponencial com jitter, `Retry-After` e até cinco novas tentativas automáticas por etapa. Persistir progresso e permitir retomar manualmente. Diferenciar cota esgotada, política, arquivo local ausente e cancelamento. Cancelar uma tarefa em andamento não revoga um link já criado.
- Confirmar tamanho final e marcar `sharing`. Aplicar [permissions.create](https://developers.google.com/workspace/drive/api/reference/rest/v3/permissions/create) **só ao arquivo** com `POST /drive/v3/files/{id}/permissions` e `{"type":"anyone","role":"reader","allowFileDiscovery":false}`. Ao repetir, verificar se a permissão já existe. Obter `webViewLink` com `files.get`, salvar `shared` e enviar `CF_UNICODETEXT` pela thread Win32 com `OpenClipboard(hwnd_oculto_do_daemon)` com HWND válido não nulo, `EmptyClipboard`, `SetClipboardData` e `CloseClipboard`. Alocar memória móvel e transferir posse somente em sucesso. Se ocupada, repetir brevemente e oferecer Copiar link.
- Se política da conta negar publicação, mostrar “Enviado, sem link público”, manter `private` como estado de publicação sem presumir revogação de acessos herdados e permitir repetir só a permissão. Nunca copiar link como público antes da confirmação. Excluir URI de retomada ao concluir, cancelar, falhar definitivamente, expirar ou desconectar. Conservar apenas para retry válido. Na partida, reconciliar o prefixo do próprio app no cofre com jobs ativos e remover órfãos. Falha de rede não encerra captura ou remux.

## 12. Implementação em lotes testáveis

Cada linha delimita os arquivos do lote, incluindo testes. Caminhos de módulos são relativos a `src/`, chaves expandem nomes com sufixo `.rs`. `@` indica raiz. A coluna de teste acrescenta exatamente `tests/<nome>.rs`. As listas incluem tanto criação quanto alteração. Fixtures são geradas em temporários exclusivos. B0 define as features futuras desligadas, B2 inclui as estruturas SQL opcionais e B1–B10 devem compilar e executar offline sem integrações.

| Lote | Arquivos de produção e apoio | Teste | Condição de aceite |
|---|---|---|---|
| B0 | `@Cargo.toml`, `@Cargo.lock`, `@README.md`, `@tests/fixtures/README.md`, `main.rs`, `lib.rs`, `capture/{mod,types}.rs` | `capabilities` | Compilar bindings de 6.2 e 6.3 sem build.rs, conferir árvore Cargo e round-trip das caixas BMFF, inclusive offsets >4 GiB. Registrar módulos indisponíveis sem abortar. |
| B1 | `lib.rs`, `daemon/{mod,actor,clock,config}.rs`, `detect/{mod,rules}.rs` | `detector` | Relógio falso, A → Alt+Tab de 2 s, 12 s e 5 min → A com mesma sessão, A → B, bloqueio, PID reciclado, acesso negado e tela ultrawide. |
| B2 | `lib.rs`, `@migrations/001_initial.sql`, `store/{mod,index,writer,retention}.rs` | `ring` | Simular 2 h, volume ausente, TTL e pin concorrente com FIFO. Nenhum pin terminal. Conferir índices, limites e pressão de I/O. |
| B3 | `store/{mod,writer,recovery}.rs`, `daemon/actor.rs` | `recovery` | Crash antes e depois de preparar, renomear e publicar. Repetir recuperação, testar máscara e trims ausentes, voz incompleta, corrupção e arquivos alheios. |
| B4 | `main.rs`, `lib.rs`, `@assets/tray.ico`, `daemon/{mod,actor,shutdown}.rs`, `platform/{mod,tray}.rs`, `ipc/{mod,protocol,pipe,client,server}.rs`, `ui/{mod,settings}.rs` | `protocol` | Win+D preserva janela. Fechar libera wgpu em 20 ciclos. Validar handles, listener paralelo, foco negado, ACL, versão, fila e reconexão. |
| B5 | `capture/{mod,types,sources,d3d11,wgc,session}.rs`, `detect/{mod,foreground,windows,process,rules}.rs`, `platform/{mod,hotkeys,priority}.rs`, `daemon/actor.rs` | `foreground` | WGC real, resize, hotkeys e 50 trocas de foco. Nenhum desktop ou vídeo fora de geração. Erro de WGC suspende. |
| B6 | `lib.rs`, `encode/{mod,mft,video,nv12,nal}.rs`, `media/{mod,init,fragment,samples}.rs`, `capture/session.rs`, `store/{writer,recovery}.rs` | `fragment` | NV12 → AVC por hardware, IDR tardio, ausência de frames, PTS crescente e decodificação independente com init. Usar AAC sintético até B7. |
| B7 | `lib.rs`, `audio/{mod,process_loopback,microphone,resample,mixer}.rs`, `encode/{mod,aac}.rs`, `capture/session.rs`, `media/fragment.rs` | `audio` | Tons distintos, dois irmãos órfãos, deriva, ausência de mic, mute e quatro AAC. Não recorrer ao mix geral em Windows incompatível. |
| B8 | `media/{mod,remux,samples}.rs`, `store/{index,retention,recovery,writer}.rs`, `daemon/actor.rs`, `ipc/{protocol,server}.rs`, `platform/hotkeys.rs` | `remux` | Comparar hashes de payloads, dois modos, corte com pausa, arquivos >4 GiB, cancelamento, SaveLast com IDR ignorado e concorrência com FIFO. |
| B9 | `ui/{mod,settings,timeline,preview,export}.rs`, `store/{mod,thumbnails,writer}.rs`, `capture/{d3d11,session}.rs`, `ipc/{protocol,client,server}.rs` | `preview` | Hover p95, seleção, lacunas, cores, duas ações locais, JPEG expirado, dois slots ocupados e nenhum flush por JPEG. |
| B10 | `@README.md`, `@tests/fixtures/README.md` | `windows_hw` | Homologar captura, GUI, memória, edição e reprodução conforme 12.2. **Encerrar o MVP aqui.** |
| B11 | `@Cargo.toml`, `@Cargo.lock`, `lib.rs`, `discord/{mod,pipe,rpc,voice}.rs`, `platform/{mod,credentials}.rs`, `daemon/{actor,config}.rs`, `store/{index,writer}.rs`, `ipc/{protocol,server,client}.rs`, `ui/{settings,timeline}.rs` | `voice` | Simular autorização negada, refresh, troca de canal, falas simultâneas em IDR tardio e FIFO. Validação real somente com acesso aprovado. |
| B12 | `@Cargo.toml`, `@Cargo.lock`, `lib.rs`, `drive/{mod,oauth,folders}.rs`, `platform/{mod,credentials}.rs`, `daemon/{actor,config}.rs`, `store/index.rs`, `ipc/{protocol,server,client}.rs`, `ui/settings.rs` | `drive` | Testar PKCE, segredo, state incorreto, refresh, conta, pasta movida à lixeira e cache por jogo sem rede real. |
| B13 | `drive/{mod,upload,permissions}.rs`, `platform/{mod,clipboard,credentials}.rs`, `store/{index,recovery}.rs`, `daemon/{actor,shutdown}.rs`, `ipc/{protocol,server,client}.rs`, `ui/{settings,export}.rs`, `@README.md` | `drive` | Simular 308, 401, 403, 409, 429, cofre e clipboard ocupado. Envio real apenas opt-in com mídia sintética. Verificar um arquivo, link e limpeza do cofre. |

### 12.1 Windows PowerShell

Executar em cada lote. Verificar o código de saída dos programas nativos inclusive no Windows PowerShell 5.1.

```powershell
$ErrorActionPreference = 'Stop'
$target = 'x86_64-pc-windows-msvc'
rustup target add $target
if ($LASTEXITCODE -ne 0) { throw 'Target MSVC indisponível' }
cargo check --locked --workspace --all-targets --target $target
if ($LASTEXITCODE -ne 0) { throw 'Falha no cargo check' }
cargo test --locked --workspace --target $target
if ($LASTEXITCODE -ne 0) { throw 'Falha no cargo test' }
```

Depois de B10, rodar as suites locais por nome. Os testes ignorados de hardware são separados da rotina normal. Só executar em sessão interativa preparada. Usar o mesmo target em todos os blocos.

```powershell
$ErrorActionPreference = 'Stop'
$target = 'x86_64-pc-windows-msvc'
cargo test --locked --target $target --test capabilities --test detector --test ring --test recovery --test protocol
if ($LASTEXITCODE -ne 0) { throw 'Falha no núcleo' }
cargo test --locked --target $target --test foreground --test fragment --test audio --test remux --test preview
if ($LASTEXITCODE -ne 0) { throw 'Falha no fluxo de mídia' }
cargo build --release --locked --target $target
if ($LASTEXITCODE -ne 0) { throw 'Falha no build release' }
cargo test --release --locked --target $target --test windows_hw -- --ignored --test-threads=1
if ($LASTEXITCODE -ne 0) { throw 'Falha na homologação' }
Get-Process -Name izanagi -ErrorAction SilentlyContinue |
    Select-Object Id, CPU, PrivateMemorySize64, WorkingSet64, Handles
```

A partir de B11 e B12, respectivamente, registrar `required-features` para os testes de extensão no manifesto e executar as suites simuladas separadamente. Em B13 repetir ambas e conferir o build combinado.

```powershell
$ErrorActionPreference = 'Stop'
$target = 'x86_64-pc-windows-msvc'
cargo test --locked --target $target --features discord-rpc --test voice
if ($LASTEXITCODE -ne 0) { throw 'Falha no RPC simulado' }
cargo test --locked --target $target --features drive --test drive
if ($LASTEXITCODE -ne 0) { throw 'Falha no Drive simulado' }
cargo check --locked --target $target --workspace --all-targets --all-features
if ($LASTEXITCODE -ne 0) { throw 'Falha no build combinado' }
```

### 12.2 Critério de saída do MVP

Registrar SO, driver, GPU, volume, resolução e versões dos programas. Cada cenário requer resultado, métricas, falhas e reprodução. Nenhuma autorização Discord ou Google é condição para aprovar B10.

- Windows 10 reduzido e Windows 11 com três fontes. GPU NVIDIA com MFT, híbrida com iGPU e ambiente sem aceleração. Sessão contínua de 2 h com GUI fechada. Medir metas de 2.1 e 6.3, FPS, p95/p99 do jogo, tempo de GPU, pressão de disco, profundidade das filas, perdas e estabilidade dos handles.
- Jogos com anti-cheat ativo (EAC, BattlEye ou Vanguard) como usuário comum, fullscreen exclusivo, borderless, ultrawide, menu estático, 50 Alt+Tabs, Win+D e GPU acima de 98% de ocupação. Registrar captura efetiva ou indisponibilidade segura. Em app protegido sem acesso a módulos, verificar classificação por identidade. Conferir que VS Code, OBS, Spotify e navegador fullscreen não viram jogos. Nenhuma cena de desktop.
- Forçar encerramento do processo, disco cheio e remoção de volume em ambiente de teste. Recuperar duas vezes. Manter modal aberto na borda FIFO, expirar TTL, cancelar remux e interromper a publicação. Verificar que o último segundo antes de SaveLast contém o marcador da jogada mesmo se o driver ignorar pedido de keyframe.
- Gerar AVC com flash e tons 440/660/880 Hz e Mix por quatro MFTs AAC, comparar as amostras de origem e exportação, medir trims e duração após duas pausas. Importar a edição em DaVinci Resolve e Premiere e confirmar três faixas selecionáveis separadamente, sem áudio duplicado ou mudo. Reproduzir Mix no VLC e no player do Windows. Registrar comportamento da edição nesses players sem presumir mixagem. Testar `elst` v1 com offset não zero e múltiplos trechos antes de liberar a junção.

### 12.3 Evidências desta revisão e limites

- Na referência, `run_wgc_tick` drena até o último frame e recria o pool no resize. Sem frame novo pode manter a textura anterior. `session.rs` envia a textura disponível com tempo de emissão e usa `source_updated` para estatística. Isso não demonstra a segurança de repetir uma janela minimizada. Em `audio_loopback.rs`, `sync_workers_map` cria um `run_pid_capture_worker` por PID e cada um ativa um cliente. A reconciliação de órfãos com identidade forte ainda exige teste real.
- Em protótipo Rust temporário no Windows build 26300, `cargo check` e execução MSVC com `windows` e `windows-core` 0.58.0, sem build.rs próprio, resolveram `ICodecAPI`, GUIDs de GOP, B-frames, bitrate e keyframe, `MFCreateDXGISurfaceBuffer`, `ID3D11VideoDevice`, `ID3D11VideoContext`, `ActivateAudioInterfaceAsync`, parâmetros de loopback e `BCryptGenRandom`. Para esses símbolos, `Win32_Media_MediaFoundation` bastou junto às features da seção 2, sem DirectShow. O teste de tipos não executou WGC, processamento real de GPU nem captura por PID.
- A enumeração por formato ativou quatro MFTs AAC com saída estéreo a 48 kHz e 128 kbit/s. Um ensaio separado via MF Sink Writer gerou MP4 sintético de 3 s com AVC e quatro AAC. Na variante de edição com três AAC, `tkhd.flags=3`, grupo zero e uma entrada `elst` v1 com origem zero, o Source Reader do Windows leu uma amostra de cada trilha ao selecioná-las separadamente. Este ensaio não valida o futuro muxer fMP4, sincronismo, cortes, NLEs ou outros players. Esses testes permanecem em B8 e B10.
