## 1. Visão Geral

Este projeto tem como objetivo implementar uma solução de rotação contextual de tela no Android Open Source Project (AOSP), considerando o estado da reprodução de vídeo.

A proposta consiste em integrar eventos de reprodução de mídia ao gerenciamento de orientação do sistema operacional, permitindo que a orientação do display seja solicitada de acordo com o estado do vídeo.

### 1.1 Comportamento Esperado

| Estado do vídeo | Orientação solicitada |
|---|---|
| Reprodução iniciada (`STARTED`) | Landscape |
| Reprodução pausada (`PAUSED`) | Portrait |
| Reprodução parada (`STOPPED`) | Portrait |
| Player liberado (`RELEASED`) | Portrait |

O desenvolvimento foi realizado na árvore AOSP Android 14, envolvendo componentes da camada de mídia e do gerenciamento de janelas e orientação do display.

**Estado da validação:** Os cenários descritos foram testados com o aplicativo Gallery. A compatibilidade com YouTube e outros aplicativos ainda precisa ser validada.
## 2. Objetivo

O objetivo é fazer com que o sistema considere o estado da reprodução de vídeo ao solicitar a orientação da tela.

O trabalho envolve duas responsabilidades principais:

1. Identificar eventos que indiquem o início, a pausa ou o encerramento da reprodução.
2. Comunicar essas mudanças ao gerenciamento de janelas para solicitar a orientação correspondente.

A solução proposta utiliza componentes da camada de mídia, um serviço de estado de reprodução e o fluxo de comunicação com o Window Manager.