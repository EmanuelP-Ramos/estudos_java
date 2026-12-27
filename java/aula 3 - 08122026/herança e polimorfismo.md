
### Herança, a chave para reutilização de código

A herança é o pilar da POO pautado na reutilização de código, a ideia é derivar uma classe de outra, lembrando que essa relação é unica, uma filha so pode ter um pai e um pai pode ter várias filhas. A lógica para usar esse conceito é a partir do questionamento "Isso é um tipo disso ?", para demonstrar melhor observe como as classes filhas **carro** e  **moto** derivam da classe pai **veículo** :

```mermaid
graph TD

P[Class veiculo]
F1[Class carro]
F2[Class moto]

P --> F1
P --> F2
```


```java
public class exemplo1{
	public static void main (String args[]){
		public class veiculo{
			private String nome;
			private LocalDate ano_lancamento;
			private int qtd_rodas;
			
			public veiculo(String nome, LocalDate ano_lancamento,int qtd_rodas){
				this.nome = nome;
				this.ano_lancamento = ano_lancamento;
				this.qtd_rodas = qtd_rodas;
			}
			
			public void barulho_motor(){
				System.out.println("emitindo som...")
			}
			
			
			public String getNome(){
				return this.nome;
			}
			
			public LocalDate getAnoLancamento(){
				return this.ano_lancamento;
			}
			
			public int getQtdRodas(){
				return this.qtd_rodas;
			}
		}
		
		public class carro extends veiculo{
			int qtd_portas;
			
			public carro(String nome, LocalDate ano_lancamento,int qtd_rodas, int qtd_portas){
				super(nome, ano_lancamento,qtd_rodas);
				this.qtd_portas = qtd_portas;
			}
			
			@override
			public void barulho_motor(){
				System.out.println("vrumvrum")
			}
			
		}
		
		public class moto extends veiculo{
			
			public moto(String nome, LocalDate ano_lancamento,int qtd_rodas, int qtd_portas){
				super(nome, ano_lancamento,qtd_rodas);
			}
			
			@override
			public void barulho_motor(){
				System.out.println("randandandan")
			}
			
		}

```

O exemplo a cima condensa dentro da classe exemplo1 uma classe pai e suas duas classes filhas, como uma moto e um carro são tipos de veiculos então a regra segue corretamente.
Mas e sobre o processo ?
Com a classe pai criada contendo atributos e métodos que são comuns em todos os seus filhos, posteriormente criamos a classe filha e usamos a palavra reservada extends + nome da classe pai, dessa forma a filha nasce já tendo acesso a atributos e métodos, essa relação de herança funciona assim :
Para atributos :
	Atributos da classe pai, mesmo declarados como private são herdados, os **valores** não, pois são específicos da classe pai, a lógica do construtor vem pelo super :
	
```java
public carro(String nome, LocalDate ano_lancamento,int qtd_rodas, int                   qtd_portas){
				super(nome, ano_lancamento,qtd_rodas);
				this.qtd_portas = qtd_portas;
			}
```

Para métodos :
	Nesse caso, para usar um método da classe pai na classe filha, é simplesmente chamar direto na classe filha `ex : civic.getAnolancamento`  vai devolver o ano de lançamento daquela instancia, mas e se precisarmos alterar ou adaptar aquele método ?
	Então faremos o seguinte processo :
		1. colocamos o @override
		2. digitamos a assinatura do metodo (nome e lista de parametros) identica
		3. reescrevemos o bloco interno do zero de acordo com o que queremos



### HERANÇA X INTERFACE X CLASSE ABSTRATA

Esses 3 conceitos fazem técnicamente a mesma coisa, fazem uma classe derivar de outra, mas cada uma tem sua especificidade de uso. Falando brevemente sobre elas aqui pois serão mais exploradas em estudos futuros.
Herança de classe instanciável é usada quando temos a relação de "é um tipo" e precisamos instanciar a classe pai.
Classe abstrata segue a mesma lógica, mantendo os códigos da classe pai pra filha herdar com a possibiliade de ter tambem metodos abstratos, esses que sao definidos na classe abstrata com corpo vazio e servem pra obrigar a classe filha a fazer a sua propria versao com um @override, uma nota importante é que classe abstrata não é instanciavel.
Interface é algo mais abstrato, por meio da substituição do extends por implements temos a mudança que é possível uma classe implementar varias interfaces ao contrario da herança que só pode herdar de uma, a interface funciona como um contrato dizendo o que a classe deve fazer, mas não como, por isso nela colocamos apenas as assinaturas dos metodos e não o corpo junto. No caso da interface, nao colocamos o construtor e, obviamente, nao é instanciavel

## POLIMORFISMO

O próximo pilar é o polimorfismo, a semântica da palavra é algo que tem várias formas, no JAVA, esse conceito é quando temos diferentes reações para uma mesma metodo onde ele reage de acordo com o que foi passado.
Antes do exemplo, é preciso mostrar suas duas maneiras : overload e override.

**OVERLOAD** : é simples, vc repete a assinatura do método, ou seja, duplica, mas muda os parametros dele fazendo com que, quando chamar o método, o que vai ser usado é o que bater certinho os parametros com os argumentos.

```java
public moto (String modelo,localdate ano_lancamento, int qtd_rodas){
	this.modelo = modelo;
	this.ano_lancamento = ano_lancamento;
	this.qtd_rodas = qtd_rodas;
}
```

```java
public moto (String modelo,localdate ano_lancamento){
	this.modelo = modelo;
	this.ano_lancamento =ano_lancamento;
	this.qtd_rodas = 2;
}
```

Acima imaginamos esses dois construtores dentro de uma classe, aí teremos a sobrecarga do construtor, ele vai criar uma instancia de acordo com os argumentos passados, se passar somente o modelo e ano lançamento, ele cria a instancia já com 2 rodas, se passar a quantidade de rodas, ele define o valor passado.

**OVERRIDE** : Esse ja foi citado anteriormente, a reescrita de código, ou seja, pegar um método da classe superior e reescrever o corpo mantendo a assinatura permite termos uma adaptabilidade à certas situações :

```java
List<Veiculo> garagem = List.of(new Carro("Onix"), new Moto("Biz"));

for (Veiculo v : garagem) {
    v.emitirSom();
}
```

Observe, temos uma lista de veiculos, quando definimos a lista com a classe pai, é permitido tambem guardar suas filhas, lista de veiculas tambem se guarda carros e motos. Dessa forma, ao fazer a iteração (passar item por item dessa lista) com um for enhaced que é pra listas, o "v" que é a variavel que receber, verificar e descartar cada item vai reagir de acordo : Quando passar carro ela faz "vrumvrum" pq o metodo emitirsom sabe que é um carro e ao iterar na moto vai fazer "randadandan" pq ele sabe que é uma moto.