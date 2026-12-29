
Lembrando do @override e seu uso na aula anterior, temos ele como anotação reservada para reescritura de método herdado, desde que o método seja identico em assinatura.

### ToString

Usalmente, temos ele na função de carregar o valor de uma descrição, aí vc pergunta, pq nao so usar um print ? a resposta é simples, se fizermos um system.out.print, teremos o endereço de memória do objeto, algo como *Produto@6d06d69c*.
O ToString nao printa nada pq nao faz sentido, temos que lembrar que o sout o java só serve pra debug ou programa de cmd, por isso ele retorna um texto, assim fica possível usar em, por exemplo, um pop up de erro de um aplicativo.

### Equals 

É bem simples o objetivo desse, é dizer dois objetos são o mesmo a partir do seu valor e não do endereço de memória que é o que aconteceria se usassemos o operador de comparação  "\==" que compara os lugares de memória, o equals usa o principio de hashcode para validar a comparação, sendo possivel reescrevê-lo para comparar atributos que queremos :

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

Para sobrescrever observe o seguinte :
Primeiro criamos uma classe :

```java
import java.util.Objects;  
  
public class pessoa {  
    String nome;  
    int idade;  
    String cpf;  
  
    public pessoa (String nome,int idade, String cpf){  
        this.nome = nome;  
        this.idade = idade;  
        this.cpf = cpf;  
    }  
  
    @Override  
    public boolean equals(Object o){  
        if (this == o) return true;  
        if (!(o instanceof pessoa)) {  
            return false;  
        }  
        pessoa outra = (pessoa) o;  
        return (Objects.equals(this.nome, outra.nome)) && (Objects.equals(this.cpf, outra.cpf));  
    }  
}
```
Note que primeiro ele verifica se são o mesmo objeto usando o operador de comparação,
depois verifica se é uma instancia do objeto e por ultimo compara os atributos.

E agora no Main vamos testar :
```java
public class hash {  
    public static void main(String[] args){  
        pessoa manel = new pessoa("manel", 21,"12345678");  
        pessoa isabella = new pessoa("isa",26,"12345678");  
        System.out.println(isabella.equals(manel));
        /// a saída sera false pq os cpfs sao iguais, mas os nomes nao
    }  
}
```

Da pra alterar o equals para que compare os atributos que desejarmos
### HashCode

Antes de apresentarmos como esse funciona, é preciso antes entender como funciona uma tabela de espalhamento, é tecnicamente uma estrutura de dados capaz de guardar informações no esquema chave:valor, nela buscando a chave pra encontrar valor especifico guardado.
O hashcode funciona como um identificador unico pra um objeto, cada objeto o mesmo hashcode e pode ser que alguns objetos gerem o mesmo hashcode, é principalmente usado em estrutura de dados como hashset e hashmap, no primeiro caso ele impede a repetição baseando nesse numero