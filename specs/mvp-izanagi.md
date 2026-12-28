# Izanagi — especificação técnica do MVP

**Estado** · proposta implementável para Windows 10/11 x64, alvo `x86_64-pc-windows-msvc`. Base do Izanagi em `a5b638e7354719a7d2fff5781cd1d3116731b42d`. O repositório inicial contém README e licença GPLv3. Este documento define trabalho futuro, inclusive os testes e as metas de desempenho.

O usuário escolhe onde guardar as últimas horas de jogo, inicia o gravador na bandeja e pode fechar completamente a interface. Ao voltar, encontra sessões por jogo, falas identificadas quando disponíveis e uma seleção que pode salvar localmente ou compartilhar. Captura, consulta e exportação local funcionam offline.

## 1. Decisões e limites verificáveis

| Decisão | Consequência observável |
|---|---|
| Um `izanagi.exe` com modos `--daemon` e `--ui` | A bandeja e os atalhos pertencem ao processo do usuário na sessão interativa. Ao minimizar, termina o processo da interface, incluindo o dispositivo wgpu. |
| Todo código do aplicativo em Rust | Reimplementar o comportamento do C++ via `windows`. Nenhum fonte C/C++ próprio, ponte FFI do Ikelos, SDK proprietário redistribuído, backend remoto ou executável de mídia auxiliar. Win32, WinRT, drivers e SQLite são componentes nativos de terceiros. |
| fMP4 com fragmentos de cerca de 5 s | Um fluxo de vídeo e quatro AAC contínuos. Três são fontes isoladas e o quarto é a mixagem pronta. Ambos os formatos de saída usam cópia de amostras. |
| Captura automática restrita à janela | Na dúvida, suspender. Nunca migrar de uma janela para o monitor silenciosamente. |
| Tempo comum monotônico | Cortes e eventos usam o tempo da captura. A interface distingue lacunas, previsões aproximadas e dados indisponíveis. |
| Integrações opcionais | Sem telemetria, transmissão, servidor permanente, overlay ou rede herdada. Só OAuth autorizado, Drive e IPC local. Sem Tauri, WebView2, Node, Electron, WebRTC ou LiveKit. |

**Compatibilidade.** Testar recursos em execução. Referência mínima de vídeo automático em Windows 10 1903+ com [CreateForWindow](https://learn.microsoft.com/en-us/windows/win32/api/windows.graphics.capture.interop/nf-windows-graphics-capture-interop-igraphicscaptureiteminterop-createforwindow), `GraphicsCaptureSession::IsSupported`, D3D11 e Media Foundation disponíveis. Em edições N, indicar ausência do Media Feature Pack quando aplicável. Para [Application Loopback](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/applicationloopbackaudio-sample/) o mínimo documentado é build 20348. Windows 10 22H2 comum (19045) fica abaixo desse mínimo. Fazer prova de ativação e captura por PID, mostrar a capacidade real e oferecer vídeo e microfone em modo reduzido. Exigir uma máquina compatível, tipicamente Windows 11, para homologar as três fontes. Nunca simular isolamento com o mix do dispositivo.

**Perfil inicial proposto.** SDR, até 1920×1080, 60 fps, H.264 a 12 Mbit/s, AAC-LC estéreo a 128 kbit/s por fluxo, duas horas, 15 GB decimais e 2 GB livres de reserva. Mostrar e permitir alterar antes de armar. Microfone, identificação por Discord e publicação por link exigem escolhas explícitas. HEVC é opcional por capacidade e tem compatibilidade menor em reprodutores. HDR, injeção no jogo, edição multicâmera, sincronização da biblioteca inteira e transmissão ficam fora.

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
    capture/{mod,types,sources,d3d11,wgc,dxgi,gdi,session}.rs
    encode/{mod,mft,video,nv12,nal,aac}.rs
    audio/{mod,process_loopback,microphone,resample,mixer}.rs
    media/{mod,init,fragment,samples,remux}.rs
    store/{mod,index,writer,retention,recovery,thumbnails}.rs
    discord/{mod,pipe,rpc,voice}.rs
    drive/{mod,oauth,folders,upload,permissions}.rs
    ui/{mod,settings,timeline,preview,export}.rs
  tests/{protocol,detector,ring,recovery,voice,remux,drive,windows_hw}.rs
  tests/fixtures/             mídias sintéticas curtas e respostas sanitizadas
```

Um pacote Cargo com biblioteca e um binário. Os nomes entre chaves indicam arquivos individuais. Compilar o executável release como subsistema Windows e incorporar o ícone via `include_bytes!`. Sem dependência de caminho, código, serviço, configurações ou processo do Ikelos. Conservar avisos e verificar a licença de qualquer trecho efetivamente copiado.

- `egui` via `eframe` com `default-features = false` e `wgpu`, `default_fonts`. Usar as versões compatíveis reexportadas. `tray-icon` com fila de mensagens Win32 no daemon. `serde`, `serde_json`, `crossbeam-channel` para canais limitados, `tokio` para I/O assíncrona, `reqwest` com TLS e streaming, `rusqlite` e JPEG via `image` com recursos mínimos. Usar um muxer ISO BMFF em Rust restrito ao perfil da seção 8. Sem FFmpeg instalado.
- `rusqlite` com `bundled` incorpora o SQLite oficial (C de terceiro) no binário. A exigência de Rust integral se aplica ao código autoral. Se abranger a árvore inteira de dependências, há conflito com SQLite via `rusqlite`. Registrar esse limite na distribuição. Nenhum compilador, runtime web ou SQLite separado no PC do usuário.
- Partir de `windows = "0.58"` e `windows-core = "0.58"` alinhados. Fixar a resolução em `Cargo.lock`. Conservar `implement`, `Foundation`, `Graphics`, `Graphics_Capture`, `Graphics_DirectX`, `Graphics_DirectX_Direct3D11`. Com prefixo `Win32_`, começar com `Foundation`, `Graphics_{Direct3D,Direct3D11,Dwm,Dxgi,Dxgi_Common,Gdi}`, `Media_{Audio,KernelStreaming,Multimedia}`, `Storage_Xps`, `Security`, `System_{Com,Com_StructuredStorage,Diagnostics_ToolHelp,Threading,Variant,WinRT,WinRT_Direct3D11,WinRT_Graphics_Capture}` e `UI_{Input_KeyboardAndMouse,Shell,WindowsAndMessaging}`. Expandir chaves individualmente no manifesto.
- Adicionar conforme os bindings utilizados `Win32_Media_MediaFoundation`, `Win32_UI_Accessibility`, `Win32_Security_Credentials`, `Win32_Security_Authorization`, `Win32_System_{Pipes,IO,Performance,Memory,DataExchange}` e `Win32_Storage_FileSystem`. Validar a compilação das APIs em B0. Não trazer XML, notificações WinRT, DirectWrite ou Direct2D apenas por estarem na referência.

### 2.1 Execução e orçamento

O processo sem argumentos encontra o daemon por mutex local e pipe. Se ausente, inicia `--daemon`, aguarda o handshake e pede `OpenUi`. O daemon mantém no máximo uma UI, inicia o próprio executável com `--ui` ou foca o existente. Abertura automática com o Windows, quando ativada, usa somente `--daemon`. Sem serviço na sessão 0 ou privilégio de administrador.

| Dono | Trabalho e limites iniciais |
|---|---|
| Thread Win32 | Manter ícone, menu, hotkeys, hook e tratamento de bloqueio/suspensão. Os callbacks postam mensagens e retornam. Recriar ícone após reinício do Explorer. |
| Ator do daemon | Único dono do estado de gravação e da geração ativa. Caixa de 128 comandos, parada e invalidação de foco com sinal dedicado prioritário. |
| Worker de vídeo MTA | Um contexto imediato D3D11 por pipeline. Pool WGC de 3, até 4 texturas NV12 próprias em uso normal. Descartar frame bruto atrasado antes de codificar. |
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
| `nc/dxgi.rs` | — | Extrair `create_d3d11_for_adapter` e `ensure_gpu_frame_copy` para `d3d11.rs`. Isolar `DxgiDuplicator`, `init_dxgi_duplicator` e `run_dxgi_tick` para testes de monitor. | Cursor composto e fallback automático para desktop. |
| `nc/gdi.rs` | — | `capture_window_printwindow_bgra` e `GdiD3d11Uploader::upload_bgra` como alternativa restrita a HWND em worker isolado. | `capture_rect_rgba`, captura de tela via `GdiReusableCapturer` e miniaturas Base64. |
| `nc/session.rs` | — | Preservar intenção de `ActiveNativeCapture::stop` com sinal e join. Dividir `NativeCaptureManager::start` em ator, produtor de frames, MFT e escritor. | Watchers, peers, ajuste por rede, pausa por falta de espectadores, canal Tauri e fallback GDI desktop. |
| `nc/stub.rs` | — | Substituir por fontes sintéticas e relógio falso nos testes. Retornar `UnsupportedPlatform` ao iniciar fora do Windows. | API duplicada com comandos de preview e streaming. |
| `native/mf_h264_encoder.cpp` | — | Reescrever `MfH264Encoder`, `configure_mft`, `convert_bgra_to_nv12`, `build_input_sample`, `pump_async_events`, `contains_idr_nalu` e `scan_annexb_param_sets` em `encode/`. Acrescentar HEVC, DTS, configuração MP4 e drain. | C++, `extern "C"`, shaders de `CursorOverlay`, GOP voltado a transmissão e pressupostos exclusivos de AVC. |
| `build.rs` | — | Deixar a vinculação Win32/MF a cargo dos bindings. | `cc::Build` para `mf_h264_encoder.cpp` e `mf_camera_capture.cpp`, lista manual de libs e `tauri_build::build`. Sem `build.rs` autoral no MVP. |
| `src/audio_loopback.rs` | `collect_ancestor_pids`, `collect_descendant_pids`, `deduplicate_process_tree_roots` | Adaptar `ActivationHandler`, `activate_process_loopback_client`, `run_pid_capture_worker` e `decode_sample_f32`. Pedir posição QPC em `GetBuffer`, adicionar mic e AAC. | Captura de sistema/complemento, modo música, Opus, WebRTC e comandos. |
| `src/global_shortcuts.rs` | `parse_accelerator_win32`, `parse_virtual_key` e testes de parsing | Manter `RegisterHotKey`, `MOD_NOREPEAT` e loop `WM_HOTKEY`, remapear IDs para salvar últimos N segundos, armar e abrir. | `AppHandle`, `emit`, ações de sala e DTOs antigos. |
| `src/tray.rs` | `mark_allow_exit` com `AtomicBool` e `Ordering::Release` | Leitura Acquire no daemon. Substituir `should_hide_to_tray_on_close`, `setup_system_tray` e restauração por `tray-icon` e processo descartável. | `Wry`, menus Tauri, estados de sala, esconder janela residente. |
| `src/sharing_banner.rs` | — | Usar só a intenção de `disable_eco_qos_for_handle` e `SetPriorityClass` no próprio processo, sob medição. A referência de `SetThreadPriority` fica em `session.rs`. | Enumeração de descendentes, manipulação de barras, `SharingBannerGuard` e polling. |
| `Cargo.toml` | Linha `0.58` de `windows` e `windows-core`, `serde` com derive e `reqwest` 0.12 como ponto de partida | Selecionar features da seção 2, revisar dependências e perfil release. | Identidade Ikelos, `tauri*`, `cc` direto, `webrtc`, `rusty-opus`, `prost` e `tokio-tungstenite`. |

## 4. Contrato do daemon e da interface

**Transporte.** Named pipe `\\.\pipe\izanagi-v1-<sid>-<session>`, acesso por DACL ao SID de logon, `PIPE_REJECT_REMOTE_CLIENTS`, primeira instância exclusiva. Validar usuário e sessão do par e PID do servidor esperado. Para operações privilegiadas aceitar apenas a UI lançada pelo daemon, com capacidade aleatória passada por handle herdado restrito. O iniciador externo só pode pedir `OpenUi`. Sem tokens em argumentos ou logs.

Prefixar cada JSON UTF-8 com comprimento `u32` little-endian de até 1 MiB. Ler parcialmente até completar, limitar clientes e tempo de handshake a 3 s. Versão major incompatível encerra conexão com erro. Campos novos opcionais são ignorados. Usar IDs opacos de texto e inteiros de 64 bits para tempos e bytes. Exemplo de troca, com valores ilustrativos:

```json
{"v":1,"id":"a1","cmd":"Export","args":{"session_id":42,"in_ms":12500,"out_ms":30200,"mode":"mixed","upload":true,"request_key":"783d6d06-9677-409d-87b4-f1033db8553d"}}
{"v":1,"id":"a1","ok":true,"result":{"export_id":9,"actual_in_ms":12000,"actual_out_ms":30200}}
{"v":1,"seq":201,"event":"ExportChanged","data":{"export_id":9,"state":"remuxing","progress":0.35}}
```

| Pedido | Resposta e efeito |
|---|---|
| `Hello{supported_versions,last_seq,instance}`, `GetSnapshot` | Identificador da instância, versão, seq atual, revisão de configuração, capacidades, estado, jogo, espaço, falhas e tarefas ativas. Reconectar com snapshot se perder evento ou trocar instância. |
| `SetConfig{expected_revision,patch}` | Validar limites, conflitos, permissões e diretórios. Persistir atomicamente ou retornar `RevisionConflict`. Nova pasta ou codec vale na próxima sessão, com fechamento controlado se solicitado. |
| `Arm{enabled}`, `SaveLast{duration_ms,request_key}` | Armar detecção ou suspender imediatamente. Atalho salva até o último fragmento confirmado, solicitando fechamento antecipado no próximo IDR para incluir o instante do clique. Informar eventual truncamento. |
| `Timeline{from_utc_ms,to_utc_ms,cursor,limit}`, `Voice{session_id,from_ms,to_ms,cursor}` | Páginas de até 500 itens, intervalos de mídia, cor, lacunas e vozes com estado inicial. Usar cursor ordenado por tempo e ID. |
| `Preview{segment_id,at_ms}` | ID, tempo real da miniatura e caminho relativo validado sob a pasta de cache, ou `Gone`. Sem frames brutos no pipe. |
| `PlanExport{session_id,in_ms,out_ms,mode}`, `Export{...,upload,request_key}` | Plano efetivo e estimativa de bytes. Revalidar disponibilidade na reserva, rejeitar plano obsoleto. Chave única retorna o mesmo job para repetição idêntica. |
| `Cancel{export_id}`, `RetryUpload{export_id}`, `Connect{provider}`, `Disconnect{provider}` | Confirmação assíncrona. Cancelar publicação não apaga MP4 local. Revogar e limpar credenciais ao desconectar. |
| `CloseUi`, `QuitDaemon` | Primeiro libera apenas a GUI. Segundo exige ação explícita Sair e dispara encerramento ordenado. |

Todo pedido recebe resposta pelo `id` ou `{v,id,ok:false,error:{code,retryable,message}}`. Códigos estáveis incluem `Busy`, `InvalidRange`, `Expired`, `DiskFull`, `Unsupported`, `AuthRequired` e `ShareDenied`. Eventos `StateChanged`, `SegmentCommitted`, `Evicted`, `VoiceChanged`, `StoragePressure`, `ExportChanged`, `IntegrationChanged` e `Fault` têm sequência crescente por instância. Progresso até 4 Hz. Desconectar consumidor lento ao exceder 256 mensagens ou 2 MiB e refazer snapshot. Nunca bloquear a captura.

**Ciclo da UI.** Ao fechar ou minimizar, salvar seleção, zoom e geometria, cancelar leituras, chamar fechamento do viewport, sair do loop e terminar `--ui`. Queda da GUI equivale a desconexão. A bandeja oferece Abrir, Gravar automaticamente, Salvar últimos N segundos e Sair. `allow_exit=false` mantém o daemon. Somente Sair ou encerramento da sessão Windows marca o flag, desarma hooks, bloqueia amostras novas, drena MFTs, finaliza fragmento válido, persiste tarefas, fecha banco e remove ícone. Em timeout, deixar pendências recuperáveis. Não depender de `Drop` para resistência a crash.

## 5. Detectar o jogo e proteger a área de trabalho

Instalar `SetWinEventHook(EVENT_SYSTEM_FOREGROUND, EVENT_SYSTEM_FOREGROUND, …, WINEVENT_OUTOFCONTEXT)` na thread com message pump. Observar inclusive o próprio app para detectar perda de foco. Ler foco inicial, monitorar término por handle de processo e reconciliar a cada 1 s e ao voltar de suspensão. Identidade de execução = HWND + PID + tempo de criação do processo. Identidade persistente = caminho canônico do executável normalizado sem distinção de caixa, ou identidade do pacote UWP resolvido. Um PID reciclado nunca herda sessão.

1. Rejeitar shell, desktop, janela própria, invisível, minimizada, cloaked, sem área cliente, tela bloqueada, processo desconhecido ou blocklist. Usar `GetForegroundWindow`, `GetWindowThreadProcessId`, `DwmGetWindowAttribute`, `MonitorFromWindow` e limites físicos com DPI por monitor. Bloqueio prevalece sobre allowlist.
2. Allowlist por caminho ou executável autoriza jogo em janela. Fora dela, exigir cobertura de pelo menos 98% do monitor em área e estilo fullscreen ou borderless, mais módulo gráfico confirmado por ToolHelp (`d3d11.dll`, `d3d12.dll`, `vulkan-1.dll` ou `opengl32.dll`). Negativa de acesso vira desconhecido, sem elevação, injeção ou interferência em anti-cheat.
3. Cruzar com sinal de atividade Discord somente se o RPC autorizado fornecer identidade verificável para o processo. Usá-lo para corroborar classificação ou desempatar candidatos. Não supor API para enumerar jogos de terceiros, nem usar presença de voz como evidência de jogo.
4. Navegadores e players fullscreen também carregam DLLs gráficas. Excluí-los por padrão, mostrar motivo da classificação e permitir modo estrito só com allowlist. Confirmar estabilidade por 750 ms antes de aceitar. A verificação automática é heurística.

| Estado e evento | Ação e destino |
|---|---|
| `Disarmed → Armed` | Carregar regras e limites. Sem criação de mídia até haver alvo. |
| `Armed → Candidate → Recording(A)` | Revalidar identidade, disco, encoder, áudio e janela. Criar sessão, definir origem de tempo e aguardar primeiro IDR. |
| A perde foco ou minimiza | Invalidar geração imediatamente, parar de aceitar vídeo, thumbnails, áudio e voz. Fechar trecho no último ponto seguro. Entrar em `Paused(A)` por tolerância configurável, padrão 10 s. |
| A retorna na tolerância | Revalidar. Abrir novo trecho com IDR, mesma sessão, lacuna visível e nova geração. |
| B confirmado enquanto A existe | Drenar apenas pacotes válidos de A, fechar vozes e sessão A com motivo `switch`, depois criar B com novos relógio relativo, áudio, inicialização e cor. Não aguardar expiração da tolerância. |
| Processo termina, prazo expira, bloqueio, suspensão ou fonte some | Fechar sessão com motivo e voltar a `Armed`. Desarmar manualmente leva a `Disarmed`. |
| Erro de disco, device lost ou mídia protegida | Suspender entrada, emitir erro. Recriar dispositivo apenas após validar o mesmo alvo. Reiniciar em nova sessão se mudar configuração de mídia. |

Cada callback carrega `generation` e tempo de origem. Conferir geração, foco, integridade do HWND e PID antes de enviar ao encoder e antes de aceitar saída pendente. Na invalidação, descartar buffers da fronteira incerta. Nunca guardar uma imagem do desktop como substituição.

**Backends.** WGC via `IGraphicsCaptureItemInterop::CreateForWindow` e `Direct3D11CaptureFramePool::CreateFreeThreaded` em BGRA8. Copiar só área válida, devolver frame, recriar pool ao mudar tamanho e manter tamanho de saída estável por ajuste proporcional com barras. Não desabilitar indicadores obrigatórios. GDI `PrintWindow` apenas se habilitado expressamente para janela compatível e em worker separado com limite de espera, no máximo uma operação pendente. Abandonar o backend em travamento, imagem inválida ou falha, sem ler o DC do desktop. Respeitar conteúdo protegido. DXGI Desktop Duplication captura a saída inteira e não garante isolamento mesmo com recorte. Implementar `AcquireNextFrame` e `ReleaseFrame` pareados, timeout normal e recriação em `DXGI_ERROR_ACCESS_LOST`, restritos ao teste manual de monitor fora do histórico automático. DXGI também fornece adaptadores e superfícies ao caminho WGC.

## 6. Relógio, vídeo e áudio

### 6.1 Uma base de tempo

Salvar na sessão `started_utc_ms`, `qpc_origin` e `qpc_frequency`. Usar aritmética inteira de 128 bits nos produtos. Converter ticks QPC absolutos em unidades de 100 ns por `ticks × 10_000_000 / frequência` e subtrair a origem convertida. WGC fornece `SystemRelativeTime` em 100 ns. Para WASAPI, a [posição QPC de GetBuffer](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/nf-audioclient-iaudiocaptureclient-getbuffer) já vem em 100 ns. Não aplicar a frequência novamente. Mapear GDI e chegada do RPC por QPC local. Usar UTC só para rótulos, ordenação entre sessões e expiração, nunca para calcular a duração de pacotes.

`timestamp_ms = floor(t_rel_100ns / 10_000)`. Todos os intervalos são semiabertos `[início,fim)` relativos à sessão, incluindo pausas. Converter pontos absolutos para vídeo em 90 kHz e áudio em 48 kHz, sem somar durações arredondadas. A precisão real fica no fMP4. Guardar duração, PTS, DTS, indicador de sync e tamanho por amostra. Sinalizar saltos, timestamps inválidos ou regressões. Fechar trecho e reiniciar no próximo IDR se não for possível manter monotonicidade. Testar alteração manual da hora, suspensão e 2 h de gravação.

### 6.2 Caminho de vídeo

1. Selecionar adaptador D3D11 por LUID e capacidade real, testar laptops híbridos. A textura própria BGRA segue para Video Processor D3D11, com escala, dimensões pares, cor SDR BT.709 e conversão NV12. Evitar cópia GPU→CPU do quadro completo.
2. `MFTEnumEx` para `MFT_CATEGORY_VIDEO_ENCODER`, NV12 → `MFVideoFormat_H264` ou `MFVideoFormat_HEVC`. Priorizar [MFTs de hardware](https://learn.microsoft.com/en-us/windows/win32/medfound/hardware-mfts) compatíveis com dispositivo e driver, inclusive NVENC quando exposto por MFT NVIDIA. Não presumir NVENC pelo vendor ID. Testar inicialização, amostra e saída real, publicar nome e modo. Tentar AVC por hardware se HEVC falhar e o usuário permitir. Software AVC somente por opção com perfil reduzido e aviso.
3. Associar `IMFDXGIDeviceManager` via `MFT_MESSAGE_SET_D3D_MANAGER` quando suportado. Destravar `MF_TRANSFORM_ASYNC_UNLOCK` em assíncronos, negociar tipos, frame rate, bitrate, perfil e `ICodecAPI`. Solicitar CBR, GOP fechado de até 1 s, sem B-frames, keyframe forçado perto do limite. Verificar efetivamente o bitstream, pois drivers podem ignorar opções.
4. Encapsular superfícies com `MFCreateDXGISurfaceBuffer` e `IMFSample`. Preservar PTS e duração da entrada. Reutilizar slot só após liberação pelo consumidor. Tratar `METransformNeedInput`, `METransformHaveOutput`, `MF_E_NOTACCEPTING`, `MF_E_TRANSFORM_NEED_MORE_INPUT`, mudança de formato e drain. Se houver reordenação sem DTS confiável, recusar esse perfil. MVP exige saída sem reordenação.
5. Converter Annex B ou fluxo com tamanhos para NALs prefixadas por tamanho de 4 bytes. Extrair SPS/PPS ou VPS/SPS/PPS, gerar `avcC` ou `hvcC`. Validar IDR AVC tipo 5 ou HEVC 19/20. Não usar apenas a flag de clean point. Alteração incompatível de parâmetros fecha sessão e cria novo init. Nunca unir configurações distintas.

### 6.3 WASAPI e AAC

- Jogo e Discord usam ativações independentes via `ActivateAudioInterfaceAsync`, `VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK` e `AUDIOCLIENT_ACTIVATION_TYPE_PROCESS_LOOPBACK`, modo `PROCESS_LOOPBACK_MODE_INCLUDE_TARGET_PROCESS_TREE`. Manter parâmetros e handler vivos até conclusão. Deduplicar raízes, validar tempo de criação e processos filhos. Se as árvores se sobrepõem sem isolamento seguro, silenciar a fonte ambígua e alertar. Reativar após reinício do Discord. O áudio do processo independe do RPC.
- Microfone usa endpoint de captura `eCapture` escolhido, em modo compartilhado, respeitando permissão do sistema e mute. Reagir a `AUDCLNT_E_DEVICE_INVALIDATED` e troca de dispositivo. Nenhum fallback automático para o dispositivo de saída global.
- Ler pacotes com `IAudioCaptureClient`, tratar `SILENT`, `DATA_DISCONTINUITY` e `TIMESTAMP_ERROR`, sempre liberar buffer. Converter formato negociado para f32 estéreo a 48 kHz. Duplicar mono, aplicar matriz de downmix quando preciso. Corrigir deriva por resampling gradual contra QPC, preencher ausências com silêncio e eliminar sobreposição. Marcar falhas e disponibilidade por trecho.
- Produzir quatro entradas PCM sincronizadas. Jogo, Discord e Microfone mantêm isolamento e respeitam mutes de privacidade. Mix = soma com ganhos configuráveis e limitador de pico, compensando latência interna. Converter para PCM16 e enviar a quatro instâncias do [encoder AAC do Windows](https://learn.microsoft.com/en-us/windows/win32/medfound/aac-encoder) a 48 kHz, 2 canais, 16.000 bytes/s, payload cru, 1.024 amostras por unidade. Extrair AudioSpecificConfig para `esds`.
- Encoders contínuos entre fragmentos, sem repetir priming a cada 5 s. Medir atraso inicial e padding final com impulso, registrar ajustes de apresentação e compensar no remux. Em uma pausa, drenar apenas o tempo válido e iniciar outra sequência. Se uma entrada faltar, manter sua trilha silenciosa com indicação na UI. Se faltar um encoder AAC, informar que o perfil de exportação dupla está indisponível antes de armar. Nunca prometer mixagem posterior gratuita.
- Meta de homologação local com flash e impulso em cada fonte: erro A/V absoluto p95 ≤ 50 ms no início e ao fim de 2 h. Medir também isolamento com tons distintos, deriva e acionamento de mute. A latência do Discord é medida separadamente.

## 7. Índice SQLite e buffer circular

### 7.1 Organização e esquema v1

Em `%LOCALAPPDATA%\Izanagi\` ficam `index.sqlite3`, configuração não secreta e logs rotativos sem dados de voz. Cada raiz local escolhida recebe um subdiretório gerenciado `IzanagiBuffer/<uuid>/` com marcador de propriedade. Por sessão, `<session_id>/init.mp4`, `<seq>.m4s` e `thumbs/<seq>-<pts>.jpg`. Caminhos no índice relativos à raiz da sessão. Manter a associação ao volume original ao mover a configuração. Exports ficam em diretório independente e sobrevivem à FIFO. Não aceitar raiz de exportação dentro do buffer, caminho remoto, travessia, junction ou reparse point que escape da raiz.

Usar `foreign_keys=ON` e `busy_timeout=5000` em cada conexão, WAL, `synchronous=FULL` para o escritor e migrações transacionais versionadas. Leituras paginadas curtas, checkpoint periódico e limite de cache. SQL inicial executável:

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;
PRAGMA synchronous = FULL;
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
  codec TEXT NOT NULL CHECK(codec IN ('avc1','hvc1')),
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
  start_ms INTEGER NOT NULL CHECK(start_ms >= 0),
  end_ms INTEGER NOT NULL CHECK(end_ms > start_ms),
  end_utc_ms INTEGER NOT NULL,
  rel_path TEXT NOT NULL,
  size_bytes INTEGER NOT NULL CHECK(size_bytes >= 0),
  checksum TEXT,
  source_mask INTEGER NOT NULL CHECK(source_mask BETWEEN 0 AND 7),
  audio_trim_json TEXT NOT NULL DEFAULT '{}',
  state TEXT NOT NULL CHECK(state IN ('writing','ready','deleting','lost')),
  CHECK(state <> 'ready' OR (size_bytes > 0 AND checksum IS NOT NULL)),
  UNIQUE(session_id,seq),
  UNIQUE(session_id,rel_path),
  UNIQUE(session_id,segment_id)
);
CREATE INDEX seg_range ON segments(session_id,start_ms,end_ms);
CREATE INDEX seg_fifo ON segments(state,end_utc_ms,segment_id);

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
    ('queued','remuxing','local_ready','failed','cancelled')),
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
  CHECK(upload_state <> 'shared' OR
    (drive_file_id IS NOT NULL AND web_view_link IS NOT NULL))
);
CREATE INDEX export_queue ON exports(upload_state,retry_utc_ms);
CREATE TABLE export_segments (
  export_id INTEGER NOT NULL REFERENCES exports ON DELETE CASCADE,
  segment_id INTEGER NOT NULL REFERENCES segments ON DELETE RESTRICT,
  PRIMARY KEY(export_id,segment_id)
);
CREATE INDEX pinned ON export_segments(segment_id);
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

`run_no` muda a cada descontinuidade. `source_mask` usa bits 1, 2 e 4 para Jogo, Discord e Microfone disponíveis. `audio_trim_json` guarda amostras iniciais e finais a ocultar por trilha na fronteira de um trecho. `config_hash` identifica configuração de codec, resolução, escalas e descritores de áudio. `end_utc_ms` deriva da origem UTC mais tempo relativo. Validar em transação ordem, ausência de sobreposições e correspondência de eventos e miniaturas ao intervalo. IDs Discord são texto para preservar snowflakes. O índice não contém tokens, segredos nem URLs de retomada.

### 7.2 Publicação e recuperação

1. Validar marcador, volume, permissão de criação, escrita, flush, rename e espaço livre. Publicar init por arquivo temporário no mesmo diretório. Reservar `seq` crescente e linha `writing` com intervalo previsto. Um único fragmento em escrita por sessão. Persistir ajustes e eventos pendentes com essa linha. Leitores consultam somente `ready`.
2. Montar `moof` e `mdat` limitados, gravar `.m4s.part` com criação exclusiva, validar tamanhos, offsets e IDR, calcular checksum e fechar após `sync_all`. Publicar por rename no mesmo volume sem substituir arquivo existente. Usar a mesma disciplina para JPEG. Sem atomicidade presumida entre filesystem e SQLite.
3. Em transação, registrar intervalo real, bytes e checksum, reconciliar eventos, tornar `ready` e então emitir `SegmentCommitted`. Falha de JPEG não invalida mídia. Fechar último fragmento menor se íntegro.
4. Antes de armar após crash, obter exclusividade, abrir WAL, executar `quick_check` e reconciliar estado. Remover apenas `.part` gerenciados incompletos. Se o arquivo final de `writing` existir, revalidar init, sequência, amostras e tempos, recalcular bytes e checksum e promover. Se faltar ou falhar, marcar `lost` e mostrar lacuna. Finalizar `deleting` idempotentemente. Para `ready` ausente em volume montado ou corrompido, bloquear exportação e sinalizar perda. Volume desconectado fica offline sem exclusão. Quarentenar órfãos desconhecidos. Banco corrompido deve ser preservado para diagnóstico, sem limpeza às cegas.
5. Encerrar sessões abertas como `interrupted` no último ponto confirmado. Recuperar jobs de remux pela existência e validação do MP4 final ou reiniciar com os segmentos reservados. Liberar reservas de jobs terminais. Retomar uploads independentemente. Objetivo para crash do processo com disco saudável é perder no máximo o fragmento em curso. Simular interrupção antes e depois de cada rename e commit.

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
- Em `BEGIN IMMEDIATE`, conferir ausência em `export_segments` e marcar `deleting`. Em seguida excluir arquivos conhecidos e só então remover a linha e filhos. Repetir depois em caso de arquivo ocupado. Remover init e sessão encerrada quando não restar mídia ou reserva. Manter registro independente do clipe. Troca de raiz não transfere arquivos silenciosamente. Aplicar teto global ao histórico gerido e piso livre no volume de destino.
- Se tudo estiver reservado ou a pasta sumir, pausar com `StoragePressure`, avisar na bandeja e retomar somente com margem para um fragmento. Nunca apagar exports, jogos ou arquivos alheios. Upload usa o MP4 pronto e não mantém o buffer preso.

## 8. Fragmentação e exportação sem recodificação

**Layout de sessão.** `init.mp4` contém `ftyp`, `moov`, cinco `trak` com tabelas iniciais vazias e `mvex/trex`. IDs estáveis 1 = vídeo, 2 = Jogo, 3 = Discord, 4 = Microfone, 5 = Mix. Cada `.m4s` contém `moof/mfhd`, um `traf` por trilha com `tfhd`, `tfdt` v1 e `trun`, seguido de `mdat`. Usar offsets relativos ao moof, durações, tamanhos e flags explícitos, timestamps absolutos da sessão e sequência crescente. Validar limites de cada caixa e amostra com aritmética verificada.

**Rotação.** Abrir com IDR. A partir de 5 s, usar o próximo IDR confirmado como início do fragmento seguinte. Solicitar IDR antecipadamente e reservar margem até 6 s. Se o encoder não produzir limite válido no prazo, fechar o trecho decodificável dentro da cota e reconfigurar. Não começar fragmento dependente do anterior. Em imagem estática, manter cadência de saída repetindo a última textura válida apenas enquanto foco e geração estiverem válidos. Atribuir cada unidade AAC pelo seu PTS inicial a exatamente um fragmento. Uma unidade que atravessa a borda permanece no anterior. Para cobertura no começo da retenção, alinhar o início audível ao primeiro pacote disponível, indicar eventual lacuna de até uma unidade e não inventar samples.

### 8.1 Algoritmo de remux

1. A UI consulta `PlanExport`. Validar `0 ≤ in < out` em uma única sessão, sequência contínua, mesmo `run_no` e `config_hash`. Se atravessar lacuna ou jogo, oferecer dividir a seleção em arquivos independentes. Recusar área expirada. Não concatenar bytes de arquivos MP4.
2. Ler índices `trun` dos fragmentos sobrepostos e vizinhos necessários. Ajustar início ao IDR anterior ou igual, dentro do trecho. Ajustar fim à fronteira de amostra de vídeo que cobre o fim escolhido. Mostrar seleção solicitada e real **antes** de confirmar, incluindo material adicional. Se o primeiro IDR necessário expirou, exigir nova seleção. Corte em qualquer quadro sem pré-roll visível não é garantido por cópia de pacotes.
3. Revalidar o plano e inserir `exports` e todas as referências em `export_segments` sob uma única transação de escrita. Incluir vizinhos para áudio e priming quando existirem. Reservar também espaço de saída sem comprometer o piso livre. Duplicata de `request_key` com argumentos diferentes retorna conflito.
4. Para **Exportar Clipe** ou **Exportar e Enviar para o Drive**, escolher trilhas 1 e 5. Para **Exportar para Edição**, escolher 1, 2, 3 e 4, com nomes, idioma `und` e primeira de áudio padrão. Não anexar Mix à edição, nem pistas de voz, IDs ou avatares a nenhum MP4. AVC + AAC é a escolha para máxima compatibilidade. HEVC gravado continua HEVC no remux.
5. Selecionar pacotes AAC que intersectam o tempo efetivo, preservar blocos inteiros de 1.024 amostras e compensar início e fim com `edts/elst` e offsets de track. Usar uma origem comum, reescrever DTS/PTS com escalas próprias e manter sincronismo quando a primeira unidade começa antes ou depois do zero. Não zerar cada trilha independentemente. Tolerância em player que ignora listas de edição é medida e informada.
6. Escrever MP4 convencional com `ftyp`, `moov` inicial e `mdat` intercalado. Primeira passagem calcula duração, `stsd/stts/stss/stsc/stsz/co64`, offsets e edits. Segunda passagem copia payloads por blocos de até 1 MiB. Usar índice temporário em disco se tabelas ultrapassarem 8 MiB. Suportar tamanho de caixa e offsets de 64 bits. Sem decodificação, mixer ou nova instância de encoder.
7. Validar trilhas, primeira amostra, monotonicidade, duração, tamanho e leitura do arquivo `.part`. Sincronizar, renomear no destino sem sobrescrever, marcar `local_ready` e liberar reservas em transação. Em cancelamento ou erro tratado, limpar temporário e liberar reservas. Se o Drive falhar, manter o resultado local. Um retry após crash verifica o destino antes de escrever novamente.

**Exemplo de aceite.** Em 60 fps constantes, com IDR a cada segundo, uma seleção de 12,500 s a 30,200 s começa efetivamente em 12,000 s e termina em 30,200 s. O arquivo mixado contém 1 vídeo + 1 AAC e o de edição contém 1 vídeo + 3 AAC. Comparar hashes das unidades de mídia selecionadas com os payloads do arquivo final e verificar zero chamadas ao encoder no job. Alterar ganhos depois da gravação exige processar áudio e fica fora do modo rápido.

## 9. Discord local e autoria da fala

**Configuração e acesso.** Campo próprio para Discord Client ID, botão Conectar, status de autorização e opção de apagar histórico de voz. Seguir o [protocolo RPC oficial](https://docs.discord.com/developers/topics/rpc). O Client ID permite o handshake, mas sozinho não concede leitura de canais. Aplicações em desenvolvimento podem estar limitadas aos testadores autorizados. Tratar aprovação e escopos como dependências externas verificáveis no primeiro lote.

1. Abrir `\\.\pipe\discord-ipc-0` no usuário atual. Se ausente, tentar índices 1 a 9. Quadros com opcode e tamanho `u32` little-endian, JSON UTF-8 limitado, nonce por pedido, timeout, PING/PONG, CLOSE e reconexão com espera exponencial de 1 a 60 s e jitter. Enviar handshake opcode 0 com `{"v":1,"client_id":"…"}` e aguardar `READY`.
2. Usar `AUTHORIZE` com escopos permitidos e mínimos para a integração, começando por `rpc` e `identify` se necessário. Trocar o código pelo OAuth oficial do Discord em `https://discord.com/api/oauth2/token` com parâmetros da aplicação e usar `AUTHENTICATE` no pipe. A troca e renovação OAuth podem exigir HTTPS mesmo com eventos locais. Se a aplicação do usuário exigir segredo, usar só credencial própria local no Credential Manager. Jamais distribuir segredo confidencial, usar token de usuário extraído do cliente ou contornar restrições. Sem fluxo autorizado compatível, manter pistas indisponíveis e explicar o motivo.
3. Assinar `VOICE_CHANNEL_SELECT`, consultar `GET_SELECTED_VOICE_CHANNEL` e obter participantes e atualizações `VOICE_STATE_CREATE/UPDATE/DELETE`. Cancelar inscrições antigas ao mudar de canal. Assinar `SPEAKING_START` e `SPEAKING_STOP` com `args.channel_id` e confirmar respostas. Resolver `user_id` por cache do canal para `username` e hash de avatar. O evento de fala pode trazer só o ID. Usar rótulo provisório até resolver e iniciais se não houver imagem local.
4. Carimbar chegada em QPC antes de enfileirar. Associar sessão, canal e geração. Guardar start/stop ordenados por `timestamp_ms,event_id`, deduplicar por estado de `(canal,usuário)` e permitir falas simultâneas. Um segundo está ativo se o intervalo de fala intersectar aquele segundo. Identificar “Você” pelo ID autenticado, quando houver evento próprio. Ausência de evento não prova silêncio.
5. Dividir uma fala longa nas bordas de segmentos com stop e start sintéticos em timestamps coincidentes. Vincular o stop de fechamento ao segmento anterior e o start ao próximo. Ao apagar o primeiro, o restante continua interpretável. Unificar visualmente pares contíguos. Em pausa, saída, crash, troca de canal ou desconexão, fechar falas abertas no último tempo válido com `synthetic=1`, sinalizar intervalo desconhecido e reassinar ao voltar. Não reconstruir falas perdidas por adivinhação.

O Discord fornece atividade detectada pelo cliente, sem relógio de gravação compartilhado. A timeline indica o instante observado e permite compensação manual de latência em ms na visualização, preservando o carimbo original. Não há garantia de precisão acústica por pessoa. A faixa Discord é o som do aplicativo, inclusive possíveis notificações, e não uma faixa de áudio por participante. Desativar o RPC não afeta a captura WASAPI.

## 10. Experiência nativa

- **Configurações.** Pasta, retenção, teto GB, piso livre, bitrate, resolução, fps, codec e capacidade de hardware. Prévia do custo atualizada durante a edição. Regras por executável, tolerância de foco, atalhos, fontes de áudio, mute e ganhos. Separar painéis de Discord e Google, com teste de conexão, privacidade, erros e desconexão.
- **Histórico contínuo.** Eixo horizontal de tempo real, zoom, pan, marcador, seleção por duas alças e teclado. Mostrar blocos por sessão, separador e nome nas trocas de jogo, pausas hachuradas e trecho ainda não confirmado indisponível para corte. Atribuir cor determinística por `exe_key` com resolução de colisões na paleta e gravar em `games`. Preservar cor em reaberturas e diferenciar por rótulo e padrão além da cor. Exibir linhas por pessoa, incluindo falas sobrepostas, origem incerta e ausência de RPC.
- **Hover Frame Preview.** A cada 2 s selecionar uma textura aceita, reduzir na GPU para 160×90 com barras, ler apenas a imagem pequena e comprimir JPEG fora da thread de captura. Indexar o PTS real. Pré-carregar vizinhos da área visível e manter LRU de até 128 texturas na GUI. Cancelar pedidos obsoletos, tratar remoção pela FIFO e mostrar placeholder sem bloquear a renderização. Meta p95 ≤ 50 ms com cache quente. Não abrir decodificador de vídeo no hover.
- **Precisão da prévia.** Por padrão, encaixar o marcador de preview no JPEG mais próximo do mesmo trecho e mostrar o seu horário exato e distância até o ponteiro. Com cadência regular de 2 s o erro interior pode chegar a 1 s. Um JPEG esparso não representa todos os quadros. Para inspeção exata em qualquer quadro, oferecer modo denso opcional que gera e indexa uma miniatura por PTS de vídeo apresentado. Vincular PTS repetidos ao mesmo conteúdo quando aplicável, recalcular orçamento e alertar sobre custo. Se faltar a miniatura correspondente, sinalizar indisponibilidade em vez de rotular uma aproximação como exata. Validar desempenho antes de habilitar o modo denso.
- **Split button.** Principal **Exportar Clipe**. Seta com **Exportar para Edição** e **Exportar e Enviar para o Drive**. Mostrar trilhas, tempos efetivos, tamanho, alvo, visibilidade e estado da tarefa. Com auto-upload ativado para clipes mixados, indicar destino também na ação principal. Edição permanece local. Seleção inválida desabilita a ação com motivo. Link e tentativa de cópia ficam disponíveis no histórico mesmo com GUI fechada.

## 11. Google Drive API v3

O usuário configura Client ID **de aplicativo Desktop** do próprio projeto Google Cloud com Drive API ativada, pasta raiz (padrão `GameClips`), subpastas por jogo e envio automático de clipes mixados. O destino padrão é Meu Drive. Auto-upload desligado na instalação. Explicar que qualquer pessoa com o link poderá ver e repassar o clipe, inclusive áudio. Ao habilitar a automação, obter consentimento para esse comportamento e para a cópia do link. O comando explícito de envio funciona mesmo com automação desligada. Nunca publicar automaticamente o buffer, as faixas de edição, o índice ou as miniaturas.

### 11.1 Autorização local

1. Seguir [OAuth 2.0 para aplicativos desktop](https://developers.google.com/identity/protocols/oauth2/native-app). Usar navegador do sistema, authorization code + PKCE S256, verifier aleatório por tentativa e `state` imprevisível de uso único. Escutar em `127.0.0.1` com porta efêmera e redirect exato `http://127.0.0.1:<porta>/`. Limitar método, host, origem de rede, tempo e tamanho do callback. Não registrar query, códigos ou tokens. Fechar listener após resposta válida, cancelamento ou 3 min.
2. Abrir `https://accounts.google.com/o/oauth2/v2/auth` com `client_id`, `redirect_uri`, `response_type=code`, `state`, `code_challenge`, `code_challenge_method=S256`, `access_type=offline` e [escopo mínimo](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) `https://www.googleapis.com/auth/drive.file`. Solicitar novo consentimento somente quando necessário. Tratar recusa sem alterar o arquivo local.
3. Validar `state` e trocar código via POST form em `https://oauth2.googleapis.com/token` com `grant_type=authorization_code`, `code`, `code_verifier`, mesmo redirect e Client ID. Aceitar parâmetro adicional de credencial Desktop quando requerido pelo cliente configurado. Cliente nativo é público. Uma futura identidade distribuída pelo projeto depende de configuração e verificação no Google, sem embutir segredo confidencial.
4. Identificar a conexão por cliente e conta, por exemplo `about.get(fields=user(permissionId))`. Armazenar refresh token em Windows Credential Manager com `CredWriteW` e `CRED_TYPE_GENERIC`, alvo `Izanagi/Google/<client>/<account>`, persistência local do usuário. Access token em memória até expirar. Renovar com `grant_type=refresh_token` sob exclusão mútua, conservar refresh anterior se não houver substituto. Em `invalid_grant`, suspender fila da conta e pedir reconexão. Na desconexão, revogar quando possível, chamar `CredDeleteW`, limpar cache e bloquear reenvio em conta diferente. Não salvar segredos em SQLite, arquivo de config, logs ou mensagens da UI.

### 11.2 Criar e reutilizar a pasta

Implementar `ensure_folder(account_key,parent_id,name) -> folder_id` serializado por chave. Normalizar o nome, remover caracteres de controle e separadores, usar valor estável em caso de nome vazio e diferenciar jogos homônimos. Primeiro resolver `("root","GameClips")` ou a pasta configurada. Se habilitado, repetir com `(folder_id_raiz,nome_do_jogo)`. A [pasta do Drive](https://developers.google.com/workspace/drive/api/guides/folder) é um recurso `files`.

1. Consultar `drive_folders` por cliente/conta, pai e nome. Reutilizar ID válido sem busca por upload. Revalidar após 24 h com `files.get(fields=id,name,parents,mimeType,trashed,capabilities(canAddChildren))` ou após erro indicando destino inválido. Invalidar descendentes quando trocar o pai.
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
- Enviar `PUT` em blocos de 4 MiB, múltiplos de 256 KiB exceto último, com `Content-Length` e `Content-Range: bytes início-fim/total`. Em 308, ler `Range` e continuar do byte confirmado. Após queda, consultar a sessão com PUT vazio e `Content-Range: bytes */total`. Se expirada, conferir o ID reservado e tamanho no Drive antes de reiniciar. Em resposta ambígua ou conflito, verificar também o identificador do job. Não criar duplicata.
- 401 permite uma renovação e repetição. 429, 5xx e limites transitórios usam espera exponencial com jitter, `Retry-After` e até cinco novas tentativas automáticas por etapa. Persistir progresso e permitir retomar manualmente. Diferenciar cota esgotada, política, arquivo local ausente e cancelamento. Cancelar uma tarefa em andamento não revoga um link já criado.
- Confirmar tamanho final e marcar `sharing`. Aplicar [permissions.create](https://developers.google.com/workspace/drive/api/reference/rest/v3/permissions/create) **só ao arquivo** com `POST /drive/v3/files/{id}/permissions` e `{"type":"anyone","role":"reader","allowFileDiscovery":false}`. Ao repetir, verificar se a permissão já existe. Obter `webViewLink` com `files.get`, salvar `shared` e enviar `CF_UNICODETEXT` pela thread Win32 com `OpenClipboard`, `EmptyClipboard`, `SetClipboardData` e `CloseClipboard`. Alocar memória móvel e transferir posse somente em sucesso. Se ocupada, repetir brevemente e oferecer Copiar link.
- Se política da conta negar publicação, mostrar “Enviado, sem link público”, manter `private` como estado de publicação sem presumir revogação de acessos herdados e permitir repetir só a permissão. Nunca copiar link como público antes da confirmação. Excluir URI de retomada do cofre ao concluir. Falha de rede não encerra captura ou remux.

## 12. Implementação em lotes testáveis

Cada lote deve caber em uma mudança revisável. Adicionar primeiro as fixtures e testes citados. Os nomes são contratos propostos para a implementação. O commit base ainda não tem manifesto Cargo. Executar os comandos a partir da raiz após B0, com Rust MSVC estável, Visual Studio Build Tools com linker MSVC e Windows SDK. Testes normais usam diretório temporário exclusivo, relógio falso e transportes em memória, sem contas nem hardware obrigatórios.

| Lote | Entrega | Critério de aceite e teste proposto |
|---|---|---|
| B0 | Manifesto, lock, processos mínimos e diagnóstico de capacidades | `cargo check` funciona, `cargo tree` sem stack proibida. `capabilities` distingue WGC, loopback, AAC, MFT/driver e acesso RPC indisponível sem abortar. |
| B1 | Relógio e máquina de estados puros | `detector` cobre A → Alt+Tab → A, A → B, expiração, blocklist, PID reciclado, QPC e relógio de parede alterado. Zero entrada fora do alvo. |
| B2 | Migração, writer e FIFO com mídia sintética | `ring` simula 2 h, teto baixo, tempo, reserva, volume ausente e pin concorrente. Limpeza mantém apenas dados elegíveis. |
| B3 | Recuperação de falhas | `recovery` injeta interrupção em escrita, rename, commit, exclusão e remux. Rodar recuperação duas vezes produz o mesmo índice sem arquivo externo removido. |
| B4 | Daemon, pipe, bandeja e GUI descartável | `protocol` cobre frames parciais, versão, autorização, reconexão, fila cheia e jobs idempotentes. Abrir/minimizar 20 vezes deixa um daemon, sem UI ou dispositivo wgpu residente. |
| B5 | Hook real, hotkeys e captura por janela | `foreground` valida foco, janela UWP, resize, bloqueio, conflito de tecla e saída. Testar WGC, GDI e DXGI isoladamente. Nenhum desktop no histórico após 50 trocas de foco. |
| B6 | H.264 MFT, NV12 e fragmentos fMP4 | `fragment` verifica IDR, timestamps, offsets, 5 s nominais, flush e mudança de formato. Decodificar init + cada fragmento isolado. Confirmar GPU em máquina compatível. |
| B7 | WASAPI e mixagem | `audio` usa tons por processo e impulso no mic, testa reativação, silêncio, mutes e quatro AAC. No Windows sem loopback, indicar limitação e nunca capturar mix geral. |
| B8 | Remux local e atalho | `remux` valida trilhas, hashes, cortes, >4 GiB por fixture esparsa, cancelamento e pausa. Abrir os dois MP4 em player e editor com múltiplas faixas. |
| B9 | Discord | `voice` simula frames fragmentados, autorização negada, fala simultânea, troca de canal, perda do pipe, FIFO entre start e stop. Validar com aplicação autorizada e dois participantes. |
| B10 | Timeline, miniaturas e split button | `preview` valida cor estável, lacunas, JPEG expirado, horário real, zoom e modos de saída. Verificar hover sem decoder de vídeo e medir p95. |
| B11 | OAuth e pastas com transporte falso | `drive` testa state errado, PKCE, refresh, conta diferente, nomes escapados, cache, duplicidade, pai removido e pasta por jogo. Nenhum segredo em disco aberto. |
| B12 | Upload retomável e compartilhamento | `drive` simula 308, timeout após sucesso, 401, 403, 429 e clipboard ocupado. Teste real opt-in com clipe sintético confirma pasta, um arquivo, link de leitura e cópia. |
| B13 | HEVC e homologação contínua | `windows_hw` verifica retorno a AVC por escolha, perda de dispositivo, 2 h de estabilidade, variação de RAM e A/V, disco cheio e encerramento forçado. Publicar medições por build, CPU, GPU, driver e volume. |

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

Exemplos de suites após criar os respectivos arquivos. Manter cenários com dispositivos reais em `#[ignore]` e executá-los em sessão interativa dedicada, com mídia sintética e consentimento para integrações externas.

```powershell
cargo test --locked --test ring --test recovery
if ($LASTEXITCODE -ne 0) { throw 'Falha na retenção ou recuperação' }
cargo test --locked --test detector --test protocol --test remux
if ($LASTEXITCODE -ne 0) { throw 'Falha no fluxo local' }
cargo test --locked --test voice --test drive
if ($LASTEXITCODE -ne 0) { throw 'Falha nas integrações simuladas' }
cargo test --release --locked --test windows_hw -- --ignored --test-threads=1
if ($LASTEXITCODE -ne 0) { throw 'Falha de homologação no Windows' }
cargo build --release --locked
if ($LASTEXITCODE -ne 0) { throw 'Falha na compilação release' }
Get-Process -Name izanagi | Select-Object Id, CPU, PrivateMemorySize64, WorkingSet64, Handles
```

### 12.2 Critério de saída do MVP

Homologar Windows 10 com recursos reduzidos e Windows 11 com as três fontes. Incluir uma GPU NVIDIA com MFT para validar aceleração e uma configuração sem HEVC. Gravar duas horas em segundo plano com GUI encerrada, trocar jogos, bloquear a tela, provocar crash e reiniciar. Conferir retenção, uso de RAM, integridade das sessões, sincronismo e ausência de desktop. Exportar os mesmos intervalos nos dois modos e conferir que o caminho local funciona com rede e Discord desligados. Testar separadamente o acesso real a voz e Drive com conta de teste. Registrar como pendente qualquer integração sem autorização ou hardware disponível. Simulações sozinhas não homologam esses caminhos.
