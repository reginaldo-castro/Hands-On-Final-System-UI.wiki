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
## 3. Investigação e Abordagens Iniciais

Durante o desenvolvimento, foram investigadas diferentes partes do AOSP para identificar um mecanismo confiável de detecção da reprodução de vídeo e um caminho adequado para controlar a orientação.

### 3.1 MediaPlayerService e NuPlayer

Inicialmente, foram explorados componentes da camada de mídia, incluindo MediaPlayerService e NuPlayer, para consultar o estado de reprodução.

A abordagem foi compilada, mas, durante os testes com Gallery, a consulta retornava `videoPlaying=false` mesmo enquanto o vídeo estava sendo reproduzido.

Por esse motivo, essa consulta não forneceu, nos testes realizados, o estado necessário para controlar a rotação.

### 3.2 MediaSession

Também foi investigado o uso de sessões de mídia.

Foi possível identificar a sessão associada ao Gallery, mas a identificação da sessão, isoladamente, não resolveu a obtenção do estado necessário para a política de rotação.

### 3.3 Política de Orientação do Android

Foram analisados componentes e métodos responsáveis pelo gerenciamento de orientação, incluindo:

- `PhoneWindowManager`
- `rotationForOrientation()`
- `DisplayRotation`

Essa investigação ajudou a compreender a separação entre a detecção de um evento de mídia e a aplicação de uma solicitação de orientação ao display.

### 3.4 Problema com setUserRotation()

Durante os testes, chamadas manuais pelo Binder/ADB para solicitar a rotação funcionaram. Entretanto, a chamada automática por `setUserRotation()` não produzia o resultado esperado naquele caminho.

A investigação indicou que o fluxo do display padrão podia passar pelo Settings Provider, gravar a configuração e retornar, deixando a aplicação efetiva da orientação dependente do restante do fluxo do sistema.

A principal lição foi:

> Uma chamada executada não significa necessariamente que a mudança visual esperada foi aplicada.

Foi necessário investigar o caminho completo entre o evento de reprodução, a solicitação de orientação e o gerenciamento do display.
## 4. Arquitetura da Solução

A arquitetura conecta a detecção de eventos de reprodução à comunicação com o Window Manager.

### 4.1 Fluxo Geral

```text
Player / Evento de Reprodução
          |
          v
PlaybackActivityMonitor
          |
          v
VideoPlaybackStateService
          |
          v
VideoRotationListener
          |
          v
IWindowManager.aidl
          |
          v
WindowManagerService
          |
          v
DisplayContent
          |
          v
DisplayRotation
          |
          v
Orientação do Display
```

### 4.2 Responsabilidades dos Componentes

| Componente | Responsabilidade |
|---|---|
| `PlaybackActivityMonitor` | Receber eventos de atividade dos players. |
| `VideoPlaybackStateService` | Manter e propagar o estado de reprodução de vídeo e notificar o listener. |
| `IWindowManager.aidl` | Declarar a interface de comunicação com o Window Manager. |
| `WindowManagerService` | Receber a solicitação e encaminhar o controle de rotação. |
| `DisplayContent` | Encaminhar a solicitação ao gerenciamento de rotação do display. |
| `DisplayRotation` | Controlar a política de orientação do display. |

Os componentes possuem responsabilidades distintas. O monitor de reprodução identifica eventos; o serviço de estado comunica as mudanças; e o Window Manager encaminha a solicitação ao fluxo responsável pela orientação.

## 5. Implementação

### 5.1 PlaybackActivityMonitor

O arquivo `PlaybackActivityMonitor.java`, localizado em `frameworks/base`, faz parte da camada de áudio e mídia do Android.

Durante o desenvolvimento, esse componente foi utilizado como ponto de observação dos eventos de atividade dos players.

Entre os eventos investigados estão:

- `PLAYER_STATE_STARTED`
- `PLAYER_STATE_PAUSED`
- `PLAYER_STATE_STOPPED`
- `PLAYER_STATE_RELEASED`

Esses eventos permitem identificar mudanças no ciclo de reprodução do player.

A implementação utiliza essas informações para alimentar o fluxo de estado de vídeo. O comportamento exato depende dos eventos recebidos e do tratamento implementado no código.

### 5.2 VideoPlaybackStateService.java

Foi criado o arquivo:

`frameworks/base/services/core/java/com/android/server/audio/VideoPlaybackStateService.java`

Sua finalidade é centralizar a comunicação do estado de reprodução de vídeo com o componente interessado em reagir a essa mudança.

O serviço não é responsável, por si só, por executar a rotação física do display. Ele mantém ou propaga o estado e notifica um listener registrado.

#### 5.2.1 O que é um Listener?

Um listener é um mecanismo pelo qual um componente recebe uma notificação quando determinado evento acontece.

Neste projeto, o funcionamento pode ser comparado a uma campainha:

1. O estado da reprodução muda.
2. O serviço notifica o listener.
3. O componente interessado recebe a notificação.
4. O fluxo de gerenciamento de janelas trata a solicitação de orientação.

O listener comunica a mudança, mas não representa todo o mecanismo de rotação.

Para representar essa notificação, foi utilizada a seguinte interface:

```java
public interface VideoRotationListener {
    void onVideoRotationChanged(boolean playing);
}
```

O parâmetro `playing` representa o estado recebido:

- `true`: o vídeo está sendo considerado em reprodução.
- `false`: o vídeo não está sendo considerado em reprodução.

Dessa forma, os componentes interessados podem reagir às mudanças de estado.

#### 5.2.2 Atualização do Estado e Notificação

Quando ocorre uma mudança no estado de reprodução, o serviço atualiza o valor armazenado e notifica o listener registrado.

O método utilizado para essa atualização segue a seguinte estrutura:

```java
public static void setVideoPlaying(boolean playing) {
    mVideoPlaying = playing;

    if (mListener != null) {
        mListener.onVideoRotationChanged(playing);
    }
}
```

O método realiza duas operações principais:

1. Atualiza a variável `mVideoPlaying` com o novo estado de reprodução.
2. Verifica se existe um listener registrado e, em caso positivo, envia a notificação com o estado atualizado.

Esse mecanismo permite que o componente responsável pelo gerenciamento de janelas receba as mudanças de estado e encaminhe a solicitação de orientação correspondente.
### 5.3 Comunicação com o Window Manager

Para permitir que o estado de reprodução de vídeo seja comunicado ao gerenciamento de janelas, foi utilizada a interface `IWindowManager.aidl`.

Esse arquivo define os métodos disponíveis para a comunicação entre os componentes do sistema e o `WindowManagerService`.

Foi adicionada a seguinte declaração à interface:

```java
void setVideoRotation(boolean enable);
```

O parâmetro `enable` indica se a rotação contextual baseada na reprodução de vídeo deve ser ativada:

- `true`: solicita a orientação Landscape.
- `false`: solicita a orientação Portrait.

Essa interface permite que a solicitação seja encaminhada ao `WindowManagerService`, responsável por integrar a mudança ao fluxo de gerenciamento de orientação do display.
### 5.4 WindowManagerService

O `WindowManagerService` recebe a solicitação de rotação por meio da interface `IWindowManager.aidl`.

Sua responsabilidade nesse fluxo é tratar a solicitação recebida e encaminhá-la ao componente responsável pelo gerenciamento da orientação do display.

A integração permite que o estado de reprodução comunicado pela camada de mídia chegue ao fluxo de gerenciamento de janelas.

O `WindowManagerService` atua, portanto, como ponto de comunicação entre a solicitação de rotação e os componentes internos responsáveis por aplicá-la.
### 5.5 DisplayContent

O `DisplayContent` participa do fluxo de gerenciamento de orientação do display no Android.

Após receber a solicitação encaminhada pelo `WindowManagerService`, esse componente participa do encaminhamento do controle de orientação para o `DisplayRotation`.

Essa integração permite que a solicitação de rotação contextual alcance o componente responsável por avaliar e controlar a política de orientação do display.

Assim, o `DisplayContent` atua como parte da ligação entre o gerenciamento de janelas e o controle de rotação.
### 5.6 DisplayRotation

O `DisplayRotation`, localizado em `frameworks/base/services/core/java/com/android/server/wm/`, é responsável pelo gerenciamento da política de rotação do display.

Neste projeto, esse componente foi adaptado para considerar também o estado de reprodução de vídeo.

Foi introduzida a variável `mVideoPlaying`, utilizada para armazenar essa informação, juntamente com um método para atualizar seu valor.

Quando o estado é atualizado, o método solicita uma nova avaliação da orientação por meio de `updateOrientation()`.

A lógica também considera o estado de reprodução no método `rotationForOrientation()`, permitindo que a política de orientação leve em conta se um vídeo está sendo reproduzido.

Dessa forma, o `DisplayRotation` integra o estado de reprodução ao fluxo de decisão da orientação do display, relacionando a reprodução de vídeo às solicitações de Landscape ou Portrait.
## 6. Arquivos Envolvidos no Desenvolvimento

Esta seção apresenta os arquivos relacionados ao desenvolvimento da solução de rotação contextual de tela. Eles estão organizados de acordo com os principais projetos do AOSP envolvidos no trabalho.

### 6.1 frameworks/av

Foram investigados componentes da camada de mídia responsáveis pelo gerenciamento dos players e pela reprodução de conteúdo audiovisual.

**Arquivos envolvidos durante o desenvolvimento:**

- `media/libmedia/IMediaPlayerService.cpp`
- `media/libmedia/include/media/IMediaPlayerService.h`
- `media/libmediaplayerservice/MediaPlayerService.cpp`
- `media/libmediaplayerservice/MediaPlayerService.h`
- `media/libmediaplayerservice/include/MediaPlayerInterface.h`
- `media/libmediaplayerservice/nuplayer/NuPlayer.cpp`
- `media/libmediaplayerservice/nuplayer/NuPlayerDriver.cpp`
- `media/libmediaplayerservice/nuplayer/include/nuplayer/NuPlayer.h`
- `media/libmediaplayerservice/nuplayer/include/nuplayer/NuPlayerDriver.h`

### 6.2 frameworks/base

Este projeto concentra os componentes relacionados ao gerenciamento de atividades de reprodução, à comunicação com o Window Manager e à política de orientação do display.

**Arquivos envolvidos durante o desenvolvimento:**

- `core/java/android/view/IWindowManager.aidl`
- `services/core/java/com/android/server/audio/PlaybackActivityMonitor.java`
- `services/core/java/com/android/server/audio/VideoPlaybackStateService.java`
- `services/core/java/com/android/server/display/DisplayControl.java`
- `services/core/java/com/android/server/wm/DisplayContent.java`
- `services/core/java/com/android/server/wm/DisplayRotation.java`
- `services/core/java/com/android/server/wm/WindowManagerService.java`
- `services/core/jni/Android.bp`
- `services/core/jni/com_android_server_display_DisplayControl.cpp`

**Observação:** O arquivo `VideoPlaybackStateService.java` foi criado durante o desenvolvimento da solução.

A lista inclui arquivos analisados e envolvidos nas diferentes abordagens investigadas. Para identificar precisamente quais foram alterados na versão final, é necessário conferir o diff da branch utilizada na entrega.
## 7. Testes e Validação

Os testes iniciais foram realizados com o aplicativo Gallery, utilizando diferentes estados do ciclo de reprodução de vídeo para verificar as solicitações de orientação da tela.

### 7.1 Cenários Testados

| Cenário | Evento recebido | Orientação esperada | Resultado observado |
|---|---|---|---|
| Início da reprodução | `PLAYER_STATE_STARTED` | Landscape | Landscape |
| Pausa da reprodução | `PLAYER_STATE_PAUSED` | Portrait | Portrait |
| Parada da reprodução | `PLAYER_STATE_STOPPED` | Portrait | Portrait |

Durante os testes, também foram observadas notificações relacionadas ao encerramento e à liberação do player.

### 7.2 Logs de Execução

Os logs abaixo ilustram o fluxo observado durante os testes, desde a identificação do evento de reprodução até a solicitação de mudança de orientação.

**Início da reprodução:**

```text
VIDEO STARTED
Video playback state: true
Video rotation listener registered
Video rotation listener called
Requesting Landscape orientation
```

**Pausa ou encerramento da reprodução:**

```text
VIDEO PAUSED
Video playback state: false
Video rotation listener called
Requesting Portrait orientation
```

### 7.3 Limitações da Validação

Embora os testes com Gallery tenham apresentado o comportamento esperado, a validação ainda não cobre todos os cenários possíveis.

Os seguintes pontos permanecem pendentes:

- Testar a solução em outros aplicativos de vídeo, incluindo YouTube.
- Verificar o comportamento com a rotação automática ativada e desativada.
- Avaliar a interação com aplicativos que solicitam explicitamente uma orientação específica.
- Verificar o comportamento em diferentes situações do ciclo de vida do player, incluindo sua liberação.

Portanto, os resultados apresentados demonstram o funcionamento nos cenários testados com Gallery, mas ainda não permitem afirmar compatibilidade geral com todos os aplicativos de vídeo.
## 8. Próximas Etapas

Após os testes iniciais com o aplicativo Gallery, algumas atividades ainda precisam ser realizadas para ampliar a validação da solução e avaliar sua compatibilidade com outros dispositivos e aplicativos.

As próximas etapas incluem:

1. **Portabilidade para o Moto G100:** integrar e adaptar a implementação ao dispositivo de destino.
2. **Validação dos cenários de reprodução:** testar os eventos de início, pausa, parada e liberação do player.
3. **Testes com outros aplicativos:** verificar o comportamento com YouTube e outros aplicativos que reproduzem vídeos.
4. **Verificação da rotação automática:** avaliar o funcionamento da solução com a rotação automática ativada e desativada.
5. **Compatibilidade com solicitações de orientação dos aplicativos:** verificar como a implementação se comporta quando um aplicativo solicita explicitamente uma orientação específica.
6. **Atualização da documentação:** registrar os resultados dos testes, eventuais ajustes realizados e limitações identificadas durante a validação.

Essas atividades permitirão avaliar a estabilidade da implementação em diferentes cenários de uso e identificar possíveis ajustes necessários antes de considerar a solução concluída.
## 9. Conclusão

Este trabalho apresentou o desenvolvimento de uma solução de rotação contextual de tela no AOSP Android 14, integrando informações sobre o estado da reprodução de vídeo ao fluxo de gerenciamento de orientação do display.

A implementação conecta os eventos de atividade dos players ao `VideoPlaybackStateService` e ao Window Manager, permitindo que o estado de reprodução seja considerado na solicitação de orientação da tela.

Nos testes iniciais realizados com o aplicativo Gallery, foi observado o comportamento esperado: a reprodução do vídeo solicita a orientação Landscape, enquanto a pausa e a parada solicitam Portrait.

Apesar dos resultados iniciais, a validação ainda precisa ser ampliada para outros aplicativos e dispositivos. A portabilidade para o Moto G100, os testes com YouTube e outros aplicativos de vídeo e a avaliação de diferentes configurações de rotação automática permanecem como próximas etapas.

Assim, o trabalho estabelece uma implementação inicial funcional nos cenários testados com Gallery, além de uma base para a continuidade dos testes e o aprimoramento da solução.