# Exercício: Web Service em Java com Javalin

**Nome:** Bernardo Rizzardi Barbosa  

---

## Parte 1 – Execução do exemplo

Executei o exemplo `HelloJavalin` utilizando o GitHub Codespaces, sem instalação local.

### Execução

![Execução do HelloJavalin no Codespaces](assets/Apres2-1.gif)

### Resultado

![Foto do resultado](assets/print.png)
---

## Parte 2 – Análise do código

### Códigos analisados

---

#### Código 1

```java
import io.javalin.Javalin;

public class HelloJavalin {
    public static void main(String[] a) {
        int p = Integer.parseInt(System.getenv().getOrDefault("PORT", "3000"));
        Javalin app = Javalin.create().start(p);
        app.get("/", ctx -> ctx.result("Hello World"));
    }
}
```

#### Código 2

```java
import io.javalin.Javalin;
import java.util.List;
import java.util.concurrent.ThreadLocalRandom;

public class RandomAdviceService {
    private static final List<String> ADVICES = List.of(
            "It always seems impossible, until it's done.",
            "To cleanly remove the seed from an Avocado, lay a knife firmly across it, and twist.",
            "Fail. Fail again. Fail better.",
            "Play is the true mother of invention.",
            "Remedy tickly coughs with a drink of honey, lemon and water as hot as you can take.");

    public static void main(String[] a) {
        int p = Integer.parseInt(System.getenv().getOrDefault("PORT", "3000"));
        var app = Javalin.create();
        app.get("/advice", ctx -> {
            var i = ThreadLocalRandom.current().nextInt(ADVICES.size());
            ctx.result(ADVICES.get(i));
        });
        app.start(p);
    }
}
```
---

### O que eu já conhecia

---

- Estrutura básica de uma classe Java (`class`, `public static void main`)
- Tipos primitivos e `String`
- Chamadas de métodos estáticos como `Integer.parseInt` e `System.getenv`

---

### O que descobri / era desconhecido

---

#### Lambdas em Java
```java
app.get("/", ctx -> ctx.result("Hello World"));
```
Não conhecia essa sintaxe em Java. É uma **expressão lambda** — uma função anônima passada como argumento, similar ao que já vi em outras linguagens, como Haskell. O `ctx` é o parâmetro (contexto da requisição HTTP) e `ctx.result(...)` define a resposta. Percebi que o acesso aos atributos e operações do objeto dependem da classe que a função recebe como parâmetro.

---

#### `Javalin.create()` — Factory Method

Em Java, objetos normalmente são criados com `new`. No Javalin, isso não acontece — o construtor é privado e a criação é feita por um método estático:

```java
var app = Javalin.create();
```

Ele utiliza um construtor interno abstraído e retorna o objeto pronto, com as configurações passadas devidamente designadas. Esse padrão se chama Factory Method. Os autores escolheram isso por três motivos: não depender de multiplos construtores sobrepostos, para garantir que os objetos sempre serão bem-sucedidas e ter a liberdade de retornar subclasses diferentes dependendo do contexto, de forma abstraida.

```java
import io.javalin.Javalin;

void main() {
    var app = Javalin.create(config -> {
        config.routes.get("/", ctx -> ctx.result("Hello World"));
    }).start(7070);
}
```
---

#### `ThreadLocalRandom` (em RandomAdviceService)
Gerador de números aleatórios projetado para uso em ambientes com múltiplas threads simultâneas. Eu conhecia `Math.random()`, mas não essa classe.  

---

## Referências

- [Documentação do Javalin](https://javalin.io/documentation)
- [Lambda Expressions – Oracle Docs](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [ThreadLocalRandom – JavaDoc](https://docs.oracle.com/en/java/docs/api/java.base/java/util/concurrent/ThreadLocalRandom.html)