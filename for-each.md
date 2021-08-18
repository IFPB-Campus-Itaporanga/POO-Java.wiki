Uma vez que estruturas de repetição são bastante usadas para leitura de dados estruturados em vetores/arrays e listas, uma versão simplificada do for foi criada, o for-each ou forEach.

O for-each é um recurso para iteração de coleções de dados de tipos primitivos ou de objetos (instâncias de classes de um modelo). Na sua sintaxe, estão dispensados contadores e índices. Os vetores/arrays ou listas podem ser acessados sequencialmente de forma automática, tendo cada um dos seus elementos atribuídos a uma variável de escopo do laço a cada loop/iteração.

Exemplo 1:

```java
class ExamploForEach{
  public static void main(String[] args) {
    char vogais[] = {'a','e','i','o','u'};

    for (char vogal : vogais){
        System.out.println(vogal);
    }
  }
}
```