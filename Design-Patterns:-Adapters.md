# O que é Adapter Design Patterns?
Adapter é um design pattern estrutural. Existem duas implementações do Adapter com diferentes estruturas, o de Object e o de Class. Embora possuam estruturas diferentes, eles possuem a mesma utilização: converter a interface de uma classe em uma interface esperada pelo cliente.

### Object adapter vs Class adapter
Ambas as implementações são válidas, porém suas estruturas e vantagens são diferentes.
- **Object Adapter** --> Object adapter relies on object composition to implement a Target interface in terms of (by delegating to) an Adaptee object. The adapter implements the Target operation by calling a concrete operation on the property or instance of Adaptee class.
- **Class Adapter** --> Class adapter uses inheritance to implement a Target interface in terms of (by inheriting from) an Adaptee class. This way, the concrete operation from the Adaptee class could be called directly from the implementation of Target operation.

# Aplicações
O **Adapter** deve ser usado quando a interface de uma biblioteca externa não é compatível com a interface sendo usada atualmente em uma aplicação. Essa regra também pode ser aplicada quando utilizar fontes de dados externas, APIs e quando você quer separar a conversão de data da lógica de negócio primária do seu programa.

Ele é útil quando você quer utilizar multiplas implementações que possuem funcionalidades similares mas utilizam diferentes APIs. Nesse caso, todo a implementaçõa seria feita na classe do Adapter, e o código na Domain-Layer vai utilizar a mesma interface dos adaptadores. Essa abstração do código faz os testes unitários na camada de domain serem um pouco mais fácil.