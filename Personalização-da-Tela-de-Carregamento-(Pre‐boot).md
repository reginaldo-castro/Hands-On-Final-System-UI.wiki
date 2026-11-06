# 1. Visão Geral

Este trabalho teve como objetivo personalizar a tela de carregamento exibida pelo Motorola Moto G100 (codinome `nio`) quando o dispositivo está desligado e conectado à energia. A funcionalidade, conhecida como *Pre-boot* ou *Off-mode Charging*, foi desenvolvida no contexto da personalização do LineageOS 23.2, baseado no Android 16.

A proposta foi substituir a interface convencional de carregamento por um painel personalizado com a identidade visual do DevTITANS, contendo:

- Identificação do projeto por meio do título **DevTITANS**;
- Relógio com o horário local;
- Animação do personagem Wall-E em loop;
- Porcentagem atual da bateria;
- Temperatura da bateria obtida diretamente do sensor do dispositivo;
- Barra de progresso com animação e cores que variam conforme o nível de carga.

A implementação exigiu modificações no código C++ responsável pelo desenho da tela de carregamento, além da preparação de imagens e fontes em formatos compatíveis com as limitações gráficas do ambiente Pre-boot.

# 2. Preparação do Ambiente e do Dispositivo

Antes de iniciar o desenvolvimento da personalização da tela de carregamento, foram realizados ajustes na configuração do ambiente de compilação do LineageOS 23.2 para o Motorola Moto G100.

## 2.1 Configuração dos idiomas

Inicialmente, a equipe precisava limitar os idiomas incluídos na compilação a Português (Brasil) e Inglês (Estados Unidos).

A primeira tentativa foi configurar essa restrição no arquivo geral do LineageOS:

`vendor/lineage/config/common.mk`

Entretanto, essa configuração não produziu o resultado esperado, pois o sistema de compilação continuava adicionando mais de 80 idiomas.

A solução foi transferir a configuração para o arquivo específico do dispositivo:

`device/motorola/nio/lineage_nio.mk`

Nesse arquivo, foram definidos os idiomas desejados por meio das seguintes configurações:

```makefile
PRODUCT_LOCALES := pt_BR en_US
CUSTOM_LOCALES :=
```

## 2.2 Correção do pacote WebView

Outro problema ocorreu durante a preparação inicial do ambiente. O arquivo `webview.apk`, localizado no diretório `external/chromium-webview`, estava incompleto após a obtenção do código-fonte do LineageOS.

Durante a compilação, o problema foi identificado por meio de um erro que indicava que o arquivo ZIP era inválido.

Para resolver a situação, a equipe realizou o download dos pacotes completos do WebView antes de prosseguir com o desenvolvimento das personalizações.

Esses ajustes permitiram dar continuidade à preparação e à compilação do sistema para as etapas seguintes do projeto.
# 3. Entendendo o Pre-boot e suas Limitações

Quando o celular é conectado à energia enquanto está desligado, o Android convencional ainda não foi iniciado. Nesse estágio, conhecido como *Pre-boot* ou *Off-mode Charging*, o dispositivo executa um ambiente reduzido responsável por exibir as informações básicas de carregamento.

Diferentemente da interface gráfica do Android em funcionamento normal, esse ambiente possui recursos bastante limitados:

- Não oferece suporte convencional a fontes de texto, como arquivos `.ttf` ou `.otf`.
- Não possui um reprodutor de vídeo ou suporte direto à reprodução de GIFs.
- Não disponibiliza componentes gráficos comuns, como botões, caixas de texto ou janelas.

A tela de carregamento é controlada pelo código C++ localizado em `system/core/healthd/healthd_draw.cpp`, que utiliza a biblioteca gráfica mínima `minui`.

Essa biblioteca oferece operações básicas de desenho, como preencher áreas com retângulos coloridos, exibir imagens PNG em formatos compatíveis e renderizar caracteres a partir de imagens que funcionam como grades de fontes.

Essas restrições influenciaram diretamente as decisões de implementação. Em vez de utilizar recursos gráficos convencionais do Android, foi necessário adaptar imagens, fontes e animações aos formatos e às operações suportados pelo ambiente Pre-boot.

# 4. Abordagens e Tentativas de Implementação

## 4.1 Primeira tentativa: integrar o Wall-E ao desenho original da bateria

Na primeira abordagem, a equipe tentou aproveitar a estrutura visual já existente no LineageOS. Para isso, foi utilizado o script `vendor/lineage/charger/regenerate.sh`, responsável por gerar as imagens do indicador circular de bateria (`battery_scale.png`).

A proposta consistia em modificar esse script para inserir a imagem do Wall-E no centro do círculo de bateria.

Entretanto, o resultado não atendeu às necessidades visuais do projeto. O personagem ficou pequeno e comprimido dentro do círculo, disputando espaço com o indicador de porcentagem. Além disso, essa abordagem não oferecia flexibilidade suficiente para organizar os demais elementos planejados, como o título DevTITANS, o relógio e as informações dos sensores.

Por esse motivo, a equipe decidiu explorar uma solução que permitisse desenhar cada elemento da interface separadamente.

## 4.2 Segunda tentativa: geração de animação com imagens de alta resolução

Na segunda abordagem, foi desenvolvido um script chamado `regenerate_custom.sh`, que gerava 21 quadros grandes do Wall-E com efeitos de brilho e mudanças de cor de acordo com o nível da bateria.

A intenção era incorporar toda a animação à imagem `battery_scale.png`, fazendo com que a aparência do indicador variasse conforme a carga.

No entanto, a imagem gerada ficou muito grande e exigiu mais memória do que o ambiente Pre-boot conseguia disponibilizar. Durante o carregamento, ocorreu um erro de *Out of Memory*, impedindo a utilização dessa solução.

Essa tentativa mostrou que gerar imagens animadas muito grandes não era uma abordagem adequada para as limitações de memória do ambiente.

## 4.3 Terceira tentativa: implementação personalizada em C++

Após as limitações encontradas nas abordagens anteriores, a equipe decidiu modificar diretamente o código responsável pelo desenho da tela de carregamento:

- `system/core/healthd/healthd_draw.cpp`
- `system/core/healthd/healthd_draw.h`

A proposta era desenhar individualmente os elementos da interface, incluindo o título DevTITANS, o relógio, a imagem do Wall-E, o indicador de bateria e a temperatura.

Na primeira compilação e execução no Moto G100, entretanto, apenas o círculo original da bateria era exibido. Os demais elementos não apareciam.

A investigação identificou problemas relacionados aos formatos das imagens PNG, à organização da fonte personalizada, à localização do arquivo do Wall-E nas partições do dispositivo e à configuração do relógio. Esses problemas são detalhados na seção seguinte.
# 5. Implementação da Solução Final

Durante a implementação em C++, a equipe identificou e corrigiu quatro problemas que impediam a exibição adequada dos elementos personalizados na tela de carregamento.

## 5.1 Compatibilidade dos formatos de imagem

O primeiro problema estava relacionado aos formatos de imagem PNG utilizados.

A biblioteca gráfica `minui` possui requisitos específicos para os arquivos de imagem:

- Imagens comuns, como `walle.png`, devem utilizar o formato RGB de três canais, sem transparência.
- A imagem da fonte personalizada (`percent_font.png`) deve utilizar escala de cinza de 8 bits, com apenas um canal.

Inicialmente, os arquivos estavam em formato RGBA, com quatro canais de cor. Como esse formato não era aceito pela biblioteca, as imagens não eram carregadas corretamente.

A solução foi converter as imagens para os formatos exigidos: RGB para as imagens comuns e escala de cinza para a fonte.

## 5.2 Criação da fonte personalizada

Como o ambiente Pre-boot não oferece suporte convencional a arquivos de fontes `.ttf` ou `.otf`, foi necessário utilizar uma imagem contendo os caracteres organizados em uma grade.

O arquivo `percent_font.png` funciona como uma folha de caracteres (*sprite sheet*), na qual o código C++ identifica e recorta os caracteres necessários para formar os textos exibidos na tela.

Para automatizar esse processo, foi criado o script `scripts/generate_minui_font.py`, responsável por converter a fonte escolhida para o formato compatível com a biblioteca `minui`.

Durante os testes, a primeira versão da grade apresentava problemas de corte nos caracteres. A equipe identificou que era necessário organizar os caracteres em duas linhas, permitindo representar os estilos normal e negrito. Também foi ajustada a altura máxima dos caracteres para evitar que letras como "A" fossem cortadas.

A fonte Beatles foi selecionada para a interface personalizada.

## 5.3 Instalação da imagem do Wall-E na partição vendor

Mesmo após a correção do formato de imagem, o Wall-E ainda não era exibido no Moto G100.

A investigação identificou que, nesse dispositivo, o programa responsável pelo carregamento procura os recursos gráficos no diretório `/vendor/etc/res/images/charger/`.

Entretanto, a configuração original em `vendor/lineage/charger/Android.bp` instalava o arquivo `walle.png` apenas na partição `product`.

Para resolver o problema, foi adicionado um segundo bloco de configuração, denominado `lineage_charger_walle_vendor`, com a propriedade `vendor: true`. Dessa forma, a imagem passou a ser disponibilizada também na partição `vendor`.

## 5.4 Configuração do relógio e ajuste do fuso horário

Outro problema identificado estava relacionado à exibição do relógio.

O arquivo `vendor/lineage/charger/animation.txt` não possuía a configuração `clock_display`. Sem essa linha, o código não tentava carregar a fonte necessária para exibir o horário.

Após adicionar essa configuração, o relógio passou a aparecer, mas apresentava um horário incorreto, com diferença de três ou quatro horas.

Isso ocorria porque, enquanto o dispositivo está desligado, o ambiente de carregamento utiliza o horário universal (UTC), sem carregar as configurações regionais do Android convencional.

A solução foi definir explicitamente o fuso horário brasileiro no código C++, em `healthd_draw.cpp`, utilizando:

```cpp
setenv("TZ", "BRT3", 1);
tzset();

## 5.5 Tentativa de organização dos arquivos em `vendor/devtitans`

Após a implementação inicial estar funcionando, a equipe tentou reorganizar os arquivos em um diretório separado, denominado `vendor/devtitans`, com o objetivo de reduzir as modificações diretas nos arquivos originais do LineageOS.

Entretanto, essa abordagem apresentou dois problemas durante a compilação:

1. **Conflito de regras de instalação:** dois locais diferentes tentavam instalar arquivos no mesmo diretório de recursos do carregador, causando conflitos no sistema de compilação.
2. **Consumo excessivo de memória:** a criação de diretórios adicionais de *overlays* globais fez com que o sistema de compilação reconstruísse diversos aplicativos. Após aproximadamente 54 minutos, a memória RAM disponível (15,4 GB) foi esgotada durante a compilação do aplicativo Photopicker.

Diante desses problemas, a equipe desfez a reorganização em `vendor/devtitans` e retornou à abordagem direta nos diretórios `system/core/healthd/` e `vendor/lineage/charger/`.

Para organizar a entrega sem manter os arquivos de instalação misturados à árvore principal do LineageOS, foi criado o diretório externo `devtitans_mod`, contendo os arquivos modificados e um script `install.sh` para copiá-los aos respectivos destinos.

## 5.6 Animação final do Wall-E e dashboard minimalista

Na versão final, a equipe substituiu a imagem estática do Wall-E por uma animação em loop e reformulou a interface de carregamento.

### 5.6.1 Conversão do GIF em *sprite sheet*

Como o ambiente Pre-boot não oferece suporte direto à reprodução de arquivos GIF, foi criado o script `scripts/generate_walle_anim.py` para converter a animação original em uma sequência de imagens compatível com a biblioteca `minui`.

O processo consistiu em:

- Extrair os 22 quadros do arquivo `wall_e.gif`.
- Definir o fundo das imagens em preto.
- Organizar os quadros verticalmente em uma única imagem chamada `walle.png`.
- Utilizar essa imagem como uma sequência de quadros (*sprite sheet*).

No arquivo `vendor/lineage/charger/animation.txt`, o intervalo de atualização foi ajustado de 750 ms para 100 ms por quadro, correspondendo a aproximadamente 10 quadros por segundo.

No código `healthd_draw.cpp`, a altura total da imagem é dividida pelo número de quadros. A cada atualização, um contador avança de 0 a 21, permitindo recortar e desenhar o quadro correspondente na tela. Esse processo reproduz a animação continuamente.

### 5.6.2 Desenvolvimento do dashboard minimalista

Com a animação do Wall-E em destaque, a equipe reformulou a função `draw_battery()` em `healthd_draw.cpp`, substituindo o antigo círculo de bateria por um painel organizado em três áreas:

- **Cabeçalho:** apresenta o título DevTITANS centralizado, uma linha horizontal e o relógio.
- **Área central:** exibe a animação do Wall-E com seus 22 quadros.
- **Painel inferior:** apresenta a porcentagem da bateria, a temperatura e uma barra de progresso horizontal.

A temperatura é obtida diretamente do sensor físico do dispositivo, por meio do arquivo:

`/sys/class/power_supply/battery/temp`

O valor retornado pelo sensor é expresso em décimos de grau Celsius. Por exemplo, o valor `325` corresponde a 32,5 °C.

A barra de progresso apresenta uma animação de pulso e altera automaticamente sua cor conforme o nível da bateria:

- Vermelho: abaixo de 20%.
- Laranja: de 20% a 49%.
- Azul-ciano: de 50% a 79%.
- Verde: a partir de 80%.
