A POO apresenta três princípios, que conjuntamente modelam a abstração de um projeto.

# Encapsulamento
Diretamente ligado ao conceito de abstração, esse princípio diz respeito ao agrupamento de características e comportamentos de uma determinada entidade. A representação desse princípio é a própria Classe, que assume a forma de uma unidade coesa, semanticamente homogênea. Por exemplo, a classe Carro: há uma singularidade nesse conceito, embora já saibamos que ele se decompõe em características e outras classes. 

É também por meio do encapsulamento que uma classe define o nível de acesso externo (do código de um programa) a seus componentes: público, privado ou protegido; modos de visibilidade, sobre os quais veremos mais detalhadamente posteriormente. 

# Herança

Classes e, consequentemente, objetos podem ter características e comportamentos descendentes de outras classes/objetos. Ou seja, pode-se criar uma hierarquia de classes baseando-se em um modelo. Usando como exemplo a taxonomia animal, vemos que todos os animais compartilham características comuns, porém dado que existem características que pertencem a apenas alguns e não outros, estes são agrupados em filos, classes, ordens, famílias, gêneros e espécies. 

Espécie é o nível mais específico dessa taxonomia. Há característica que só pertencem a certa espécie, mas não às demais. No entanto, sendo espécies animais estas herdam as características comuns que definem o Reino Animal. Animal no contexto de POO seria uma Classe. Tudo que um animal pode fazer uma espécie pode fazer, mas nem tudo que uma espécie pode fazer qualquer animal também pode. 

# Polimorfismo

Esse princípio da linguagem Java consiste na capacidade de que as subclasses herdem métodos da classe-mãe, mas executem comportamentos específicos. Assim, o comportamento original pode assumir uma nova forma, ser modificado. Subclasse e classe-mãe terão um ou mais métodos com a mesma assinatura, ou seja, o mesmo nome, mas poderão ter comportamentos distintos, a depender da implementação.
