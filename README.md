# Aula de Programação Orientada a Objetos em Java

Projeto de aula com classes Java para praticar modelagem e uso de objetos. Os exemplos incluem a classe [carro](b/JavaApplication1/src/b/carro.java) e a classe [principal](b/JavaApplication1/src/b/principal.java).

## Abrir o projeto

Com um JDK instalado, abra [b/JavaApplication1](b/JavaApplication1/) no Apache NetBeans. A pasta contém o arquivo Ant `build.xml` e as configurações do projeto.

## Compilar e executar sem NetBeans

O projeto está configurado para Java 19. Use um JDK 19 ou posterior que suporte `--release 19`. A partir da raiz do repositório, execute:

```sh
cd b/JavaApplication1
javac --release 19 -d build/classes src/b/carro.java src/b/principal.java src/javaapplication1/JavaApplication1.java
java -cp build/classes javaapplication1.JavaApplication1
```

A classe de entrada configurada no projeto é `javaapplication1.JavaApplication1`. Atualmente, seu método `main` está vazio, portanto uma execução bem-sucedida termina sem imprimir mensagens. As classes `carro` e `principal` também são estruturas iniciais, ainda sem atributos ou métodos. Os arquivos compilados ficam em `build/classes`; não é necessário alterar os fontes para executar esses comandos.
