# Creative Squad 5

Mod client-side para Fabric (Minecraft 26.3 e 26.4) que troca o menu principal pelo da Creative Squad 5:
panorama, logo, splash, botão de entrada no servidor e fundo na tela de conexão.

## Compilar
Requer JDK 25.

    ./gradlew build -Pmc=26.4
    ./gradlew build -Pmc=26.3

O jar sai em `build/libs/`. Para testar: `./gradlew runClient -Pmc=26.4`.

Versões do Minecraft/Fabric API: `versions/*.properties`.
O GitHub Actions compila as duas versões a cada push e guarda os jars como artefatos.

Veja `LEIA-ME.md` para a descrição de cada arquivo.

## Minecraft 26.4
O 26.4 exige Loom 1.19 e Gradle 9.8.0 (ja configurados: `loom_version=1.19.7` em `gradle.properties` e Gradle 9.8.0 no wrapper).
Fabric API 26.4: `versions/26.4.properties`. `./gradlew build` sem `-Pmc` ja compila para 26.4.
