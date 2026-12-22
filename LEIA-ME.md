# Creative Squad 5 (Fabric 26.4)

## Como usar
1. Gere um projeto base em https://fabricmc.net/develop/template/ (Minecraft 26.4, Mojang mappings, so "Fabric API").
   Isso cria o `gradlew`, `gradle/wrapper` etc.
2. Copie por cima dele: `src/`, `build.gradle`, `gradle.properties`, `settings.gradle` deste projeto
   (apague o codigo de exemplo do template).
3. Rode `./gradlew runClient` para testar, ou `./gradlew build` (jar em build/libs/).
   Precisa de JDK 25.

## O que cada parte faz
- `assets/minecraft/textures/gui/title/background/panorama_0..5.png`  -> fundo do menu
- `assets/minecraft/textures/gui/title/minecraft.png` e `edition.png`  -> transparentes (some a logo original)
- `assets/minecraft/texts/splashes.txt`                                -> splash "Creative Squad 5" (amarelo, inclinado)
- `assets/creativesquad5/textures/gui/logo.png`                        -> logo nova
- `assets/creativesquad5/textures/gui/loading_bg.png`                  -> fundo da tela de conexao
- `CsButton.java`            -> botao com texto normal / hover
- `TitleScreenMixin.java`    -> insere botao + logo no menu
- `ConnectScreenMixin.java`  -> imagem na tela "Iniciando sessao..."
- `CS5.java`                 -> IP do servidor e constantes

Se a versao exata do Fabric API / Loom nao resolver, ajuste em `gradle.properties`
(valores recomendados em https://fabricmc.net/develop).

## Versoes (26.3 e 26.4)
O mesmo codigo serve para as duas. Escolha na hora de compilar:

    ./gradlew build -Pmc=26.3     # jar creativesquad5-1.0.0+26.3.jar
    ./gradlew build -Pmc=26.4     # jar creativesquad5-1.0.0+26.4.jar (padrao)
    ./gradlew runClient -Pmc=26.3

As versoes do Minecraft/Fabric API ficam em `versions/26.3.properties` e `versions/26.4.properties`.
