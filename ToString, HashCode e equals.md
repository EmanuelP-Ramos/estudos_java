
Lembrando do @override e seu uso na aula anterior, temos ele como anotação reservada para reescritura de método herdado, desde que o método seja identico em assinatura.

### ToString

Usalmente, temos ele na função de carregar o valor de uma descrição, aí vc pergunta, pq nao so usar um print ? a resposta é simples, se fizermos um system.out.print, teremos o endereço de memória do objeto, algo como *Produto@6d06d69c*.
O ToString nao printa nada pq nao faz sentido, temos que lembrar que o sout o java só serve pra debug ou programa de cmd, por isso ele retorna um texto, assim fica possível usar em, por exemplo, um pop up de erro de um aplicativo.

### Equals 

É bem simples o objetivo desse, é dizer dois objetos são o mesmo a partir do seu valor e não do enedreço de memória que é o que aconteceria se usassemos o operador de comparação  "\==" que compara os lugares de memória :

```java
int a = 1;
int b = 1;
System.out.println(a == b )
///a saída seria "true" pq estamos falando de tipos primitivos
```

```java
String a = "A";
String b = "A";
System.out.println(a == b )
///a saída seria "false" pq está comparando o objeto por endereço de memória`
```

```java
String a = 1;
String b = 1;
System.out.println(a .equals(b) )
///a saída seria "true" pq o equals compara o valor
```

### HashCode

Antes de apresentarmos como esse funciona, é preciso antes entender como funciona uma tabela de espalhamento, é tecnicamente uma estrutura de dados capaz de guardar informações no esquema chave:valor, nela buscando a chave pra encontrar valor especifico guardado.
O hashcode trabalha dentro dessas estruturas de dados, ele serve para buscar itens sem ter que iterar um por um
