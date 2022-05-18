# O que é Design Pattern Factory?
Factory Method, também conhecido como Virtual Constructor (Construtor Virtual), pertence ao design pattern criacional. Sua intenção é definir a interface de um objeto, mas que deixe as subclasses escolher qual classe instanciar.

O Factory Method define a interface para uma classe reponsável por criar um objeto, assim deferindo a instanciação para classes específicas implementando essa interface. Isso resolve o problema de criar objetos diretamente na classe que os utiliza. Ao implementar esse pattern, subclasses podem ser escritas para redefinir o modo como um objeto é criado.

# Aplicação

O propósito primário do Factory Method é separar o código de construção do produto do código que realmente usa o produto. Como resultado, quando se precisa criar um novo produto, só precisa criar uma nova subclasse criadora que sobrepoe o factory method.

O factory method não precisa criar uma nova instância do objeto o tempo todo, assim ele reduz a utilização de recursos do sistema e reutiliza objetos já existentes ao invez de criar novos.