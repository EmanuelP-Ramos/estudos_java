
### Herança, a chave para reutilização de código

A herança é o pilar da POO pautado na reutilização de código, a ideia é derivar uma classe de outra. A lógica para usar esse conceito é a partir do questionamento "Isso faz parte disso ?", para demonstrar melhor observe como as classes filhas **carro** e  **moto** derivam da classe pai **veículo** :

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
			String nome;
			LocalDate ano_lancamento;
			int qtd_rodas;
			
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
			
			public carro(String nome, LocalDate ano_lancamento,int qtd_rodas, int                           qtd_portas){
				super(nome, ano_lancamento,qtd_rodas);
				this.qtd_portas = qtd_portas;
			}
			
			@override
			public void barulho_motor(){
				System.out.println("vrumvrum")
			}
			
		}

	

```