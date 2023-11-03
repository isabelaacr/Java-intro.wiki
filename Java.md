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
} 
```

![public static void main(String  args) {](https://github.com/isabelaacr/Java-intro/assets/118640598/0acd8eec-590a-4d94-bdad-4c15f61296f1)


O JDK é formado por diversas ferramentas de linha de comando, executadas através do prompt de comando do Windows ou de um terminal shell do Linux. 

##### Abaixo segue uma lista com algumas dessas ferramentas:

- javac, o compilador Java
- java, a JVM em linha de comando para a execução de programas compilados em bytecode.
- jdb, um programa de depuração (análise do código do programa a fim de localizar erros) simples  em linha de comando.
- javadoc, um programa que varre os arquivos fonte de nossa aplicação gerando uma documentação do código em HTML.
- jar, um programa para arquivar os arquivos de uma aplicação Java em um arquivo JAR. Esses arquivos são uma extensão do formato ZIP, e podem ser executados diretamente pela JVM, caso contenham uma aplicação executável.

![4-algoritmo](https://github.com/isabelaacr/Java-intro/assets/118640598/842b37c7-4f31-4e24-a6ac-29731ad493d1)

## Estrutura Básica de um Programa Java

#### Exemplo:

```Java
public class Exemplo01 { 

// Primeira linha define uma classe, a palavra public denota que a classe pode ser acessada fora do arquivo que foi definida

// O conteúdo da classe deve ser sempre envolvido por chaves ({ })

     public static void main(String[] args) { 

          double N1, N2, N3, N4, RES;     

          N1 = Double.parseDouble(System.console().readLine());

          N2 = Double.parseDouble(System.console().readLine());

          N3 = Double.parseDouble(System.console().readLine());

          N4 = Double.parseDouble(System.console().readLine());

          RES = (N1 + N2 + N3 + N4) / 4;       

          System.out.println(RES);

     }

}
```

## Tipos em algoritmos

<html>
<body>
<!--StartFragment-->

Tipos em Algoritmos | Tipos em Java | Tamanho em bits | Valores
-- | -- | -- | --
inteiro | byteshortintlong | 8163264 | -128 a +127 (-2^7 a 2^7-1); -2^15 a 2^15-1; -2^31 a 2^31-1; -2^63 a 2^63-1
real | float      double | 32      64 | Intervalo negativo:-3,40e+38 a-1,40e-45     Intervalo positivo: 1,40e-45 a 3,40e+38 Intervalo negativo:-1,79e+308 a-4,94e-324    Intervalo positivo:4,94e-324 a 1,79e+308
lógico | boolean | 8 | true ou false
caractere | char | 16 | Conjunto de caracteres Unicode ISSO
literal | String | variável |  

<!--EndFragment-->
</body>
</html>

## Entrada de dados

<html>
<body>
<!--StartFragment-->

Método | Converte de String para
-- | --
Boolean.parseBoolean | boolean
Byte.parseByte | byte
Double.parseDouble | double
Float.parseFloat | float
Integer.parseInt | int
Long.parseLong | long
Short.parseShort | short

<!--EndFragment-->
</body>
</html>

## Expressões

<html>
<body>
<!--StartFragment-->

Operador | Símbolo em Java
-- | -- 
Adição | +
Subtração | -
Multiplicação | *
Divisão | /
Resto da Divisão | %

<!--EndFragment-->
</body>
</html>

## Saída de dados
Quando System.out.println completa sua tarefa, automaticamente posiciona o cursor de saída (o lugar onde o próximo caractere será exibido na tela, geralmente indicado com um traço piscante) no início da próxima linha na janela de comando do terminal.

Abaixo seguem os principais padrões que podem ser utilizados:

%% - mostra um sinal de % (não é necessário informar nenhuma variável ou expressão para substituí-lo).
%d - permite mostrar valores inteiros.
%f - permite mostrar valores reais. É possível especificar quantas casas decimais se deseja colocar a vírgula. Por exemplo, “%.2f” mostraria um número com duas casas após a vírgula e “%.5f” mostraria um número com 5 casas após a vírgula. Se o número tiver menos casas do que o especificado, será completado com zeros à direita. Se tiver mais dígitos do que o especificado, será arredondado para o número de dígitos desejado.
%b - permite mostrar um valor lógico.
%c - permite mostrar um valor caractere.
%s - permite mostrar um valor literal.