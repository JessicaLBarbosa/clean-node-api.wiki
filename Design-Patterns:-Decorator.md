# O que é Design Pattern Decorator?
Decorator é um design pattern estrutural, cuja intenção é adicionar mais responsabilidades a um objeto dinamicamente. Decorators provem uma alternatica flexivel para subclassing para extender funcionalidades.

O Decorator design pattern te dá uma forma de mudar o exterior de um objeto sem mudar seu interior - ele extende as funcionalidades de um objeto envolvendo ele em um objeto de classe Decorator, deixando o objeto original sem modificações. Ele ajuda a manter um dos princípios do SOLID -- Open/Closed Principle.

# Aplicação
O Decorator deve ser usado quando você precisa adicionar responsabilidades extras a objetos dinamicamente sem afetar outros objetos. Já que todos os objetos decorator implementam a mesma interface eles podem ser usados com várias combinações.

Ele é útil quando exntensão por subclassing é impraticavel ou impossivel.

O Decorator pode simplesmente ser usado para refatorar o código base e separar componentes com dependencias de implementação compile-time em classes separadas. Como resultado o código fica mais facil de ler/manter e ao mesmo tempo mais flexivel.