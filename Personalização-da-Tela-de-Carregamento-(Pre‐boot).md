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