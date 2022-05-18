# O que é Design Pattern Builder?
Builder é um design pattern criacional cuja intenção pode ser descrita como separar a construção de um objeto complexo de sua representação de modo que o mesmo processo de construção possa criar representações diferentes.

Abstrair o processo de criação do objeto para que os passos de construção possam ser ajustados para prover diferentes representações (resultado final).

O Builder Design Pattern move a construção do objeto para objetos separados chamados de **builders**. Cada um desses builders seguem a mesma interface e implementam etapas de construção de objetos separadas. Assim se você quiser uma representação diferente de um objeto, simplesmente cria uma classe builder diferente e implemente as estapas de construção correspondentes.

# Aplicação
O Builder Design Pattern deve ser usado quando você nota multiplos construtores da mesma classe referenciando um ao outro. Ao utilizar o design pattern, você está construindo objetos passo a passo utilizando somente os passo que você realmente precisa, você não precisa mais se preocupar com constructors multiplos com parametros opicionais.

Ele deve ser usado quando você quer criar representações diferentes do mesmo produto. Ou seja, ele é aplicado quando os processos de construção são similares mas se diferenciam nos detalhes. A interface do builder define o processo enquanto os builders concretos implementam esse processo para a construção de uma determinada representação do produto.
