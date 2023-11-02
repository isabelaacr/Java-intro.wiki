# Como o hardware executa um programa?
 O usuário digita um número através do teclado, no caso da imagem este número é o 20. Este número é enviado para a CPU e depois é armazenado na memória RAM com o nome de N1. Após é realizado o próximos valor em N2. Na penúltima instrução, é pedido para calcular a soma de N1 e N2. E a última instrução é dito para a CPU que mostre no monitor de vídeo o resultado da soma.

![10-execuÃ§Ã£o programa 1](https://github.com/isabelaacr/Java-intro/assets/118640598/71636a02-eeb7-4dd5-9a49-59bb707d9b52)

![11-execuÃ§Ã£o programa 2](https://github.com/isabelaacr/Java-intro/assets/118640598/894cd68b-c406-45da-9990-7c4bbbbde32a)

![12-execuÃ§Ã£o programa 3](https://github.com/isabelaacr/Java-intro/assets/118640598/fc5aad1d-c4a7-4a8b-a2f2-8c20d0a19a9c)

## Organização da memória
Pode ser visto como um conjunto ordenado de células. Cada uma destas linhas recebe um número inteiro positivo diferente, conhecido como endereço (figura abaixo). Atualmente, as memórias podem conter até bilhões destas células.

![15-OrganizaÃ§Ã£o memÃ³ria](https://github.com/isabelaacr/Java-intro/assets/118640598/927305ba-6ec9-4889-ad03-710486339b82)

Cada célula de memória é mais conhecida como byte. Como mostrado na figura abaixo, um byte é um agrupamento de oito bits, numerados em ordem crescente, da direita para a esquerda, de 0 a 7. Diz-se que o bit 7 é o mais significativo e o bit 0 é o menos significativo.

![16-byte e bit](https://github.com/isabelaacr/Java-intro/assets/118640598/f9a9ceb5-1769-4fea-b9c5-7197b9810a04)

Cada célula de memória (byte) é, na verdade, um conjunto de oito bits. 

![17-OrganizaÃ§Ã£o memÃ³ria bits](https://github.com/isabelaacr/Java-intro/assets/118640598/3b6855d0-b0fe-48f5-800f-91ea4be4cdc4)

Unidade | Símbolo | Equivalente a
--      | --      | --
Kilobyte | KB | 1024 bytes
Megabyte | MB | 1024 KB ou 1.048.576 bytes
Gigabyte | GB | 1024 MB ou 1.073.741.824 bytes

## Sistemas de Numeração

<html>
<body>
<!--StartFragment-->

Número Decimal | Número Binário | Número Decimal | Número Binário | Número Decimal | Número Binário | Número Decimal | Número Binário
-- | -- | -- | -- | -- | -- | -- | --
0 | 0 | 5 | 101 | 10 | 1010 | 15 | 1111
1 | 1 | 6 | 110 | 11 | 1011 | 16 | 10000
2 | 10 | 7 | 111 | 12 | 1100 | 17 | 10001
3 | 11 | 8 | 1000 | 13 | 1101 | 18 | 10010
4 | 100 | 9 | 1001 | 14 | 1110 | 19 | 10011

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Dados e Instruções na Memória Binária
 Números inteiros grandes, por exemplo, podem ser armazenados em dois, quatro ou até oito bytes. A figura abaixo mostra como o número 1234, que é representado por 10011010010 (11 dígitos), pode ser armazenado na memória.

![20-NÃºmero 1234 na memÃ³ria](https://github.com/isabelaacr/Java-intro/assets/118640598/2f5e84bc-76a5-4eb3-8f80-72449a59de6c)

Considerando como exemplo a palavra “BANANA”, podemos imaginar sua representação na memória do computador (considerando a codificação ASCII) como mostrado na figura abaixo. Como na codificação ASCII cada símbolo recebe um número menor que 255, podemos representar cada letra da palavra em um byte. Assim, a palavra toda ocuparia seis bytes na memória.

![21-BANANA na memÃ³ria](https://github.com/isabelaacr/Java-intro/assets/118640598/a8f64133-ea85-41f1-89ba-22d3fed62621)
