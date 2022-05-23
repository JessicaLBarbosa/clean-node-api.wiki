# O que é Design Pattern Builder?
O Builder é um padrão de projeto criacional que permite a você construir objetos complexos passo a passo. O padrão permite que você produza diferentes tipos e representações de um objeto usando o mesmo código de construção.

O padrão Builder sugere que você extraia o código de construção do objeto para fora de sua própria classe e mova ele para objetos separados chamados builders. “Builder” significa “construtor”, mas não usaremos essa palavra para evitar confusão com os construtores de classe.

O padrão organiza a construção de objetos em uma série de etapas. Para criar um objeto você executa uma série de etapas em um objeto builder. A parte importante é que você não precisa chamar todas as etapas. Você chama apenas aquelas etapas que são necessárias para a produção de uma configuração específica de um objeto. Algumas das etapas de construção podem necessitar de implementações diferentes quando você precisa construir várias representações do produto.

Nesse caso, você pode criar diferentes classes construturas que implementam as mesmas etapas de construção, mas de maneira diferente. Então você pode usar esses builders no processo de construção (i.e, um pedido ordenado de chamadas para as etapas de construção) para produzir diferentes tipos de objetos.

# Aplicabilidade
O Builder Design Pattern deve ser usado quando você nota multiplos construtores da mesma classe referenciando um ao outro. Ao utilizar o design pattern, você está construindo objetos passo a passo utilizando somente os passo que você realmente precisa, você não precisa mais se preocupar com constructors multiplos com parametros opicionais.

Ele deve ser usado quando você quer criar representações diferentes do mesmo produto. Ou seja, ele é aplicado quando os processos de construção são similares mas se diferenciam nos detalhes. A interface do builder define o processo enquanto os builders concretos implementam esse processo para a construção de uma determinada representação do produto.
