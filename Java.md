# Java

![java](https://github.com/isabelaacr/Java-intro/assets/118640598/90e69127-5d90-49e7-b9be-e6c25af8674c)

Programas em Java são compilados para uma linguagem intermediária chamada de bytecode. O bytecode, por sua vez, é executado por um interpretador chamado Máquina Virtual Java (JVM – Java Virtual Machine). Como o bytecode é interpretado mais rapidamente do que o código-fonte Java do programa consegue-se um desempenho próximo ao de um programa compilado com a vantagem de poder executá-lo em qualquer computador com uma JVM.

![java](https://github.com/isabelaacr/Java-intro/assets/118640598/830fa026-2cdd-4202-8901-e039f6d6ed6c)

## Olá mundo!

```Java
public class OlaMundo {
    public static void main(String[] args) {
        System.out.println("Olá, Mundo!");
    }
} ```

O JDK é formado por diversas ferramentas de linha de comando, executadas através do prompt de comando do Windows ou de um terminal shell do Linux. 

##### Abaixo segue uma lista com algumas dessas ferramentas:

**javac, o compilador Java**
**java, a JVM em linha de comando para a execução de programas compilados em bytecode.**
**jdb, um programa de depuração (análise do código do programa a fim de localizar erros) simples em linha de comando.**
**javadoc, um programa que varre os arquivos fonte de nossa aplicação gerando uma documentação do código em HTML.**
**jar, um programa para arquivar os arquivos de uma aplicação Java em um arquivo JAR. Esses arquivos são uma extensão do formato ZIP, e podem ser executados diretamente pela JVM, caso contenham uma aplicação executável.**