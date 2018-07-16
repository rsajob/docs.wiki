Недавно перевёл проект на Toothpick. Решил частично перевести документацию и сделать основные заметки что к чему.

[toothpick/wiki](https://github.com/stephanenicolas/toothpick/wiki)

# Scopes

Scope - это одна из основных концепций в Toothpick. На самом деле это важно для всего DI в целом, но Toothpick явно выделяет его для разработчиков. 

## Scopes, создание инстенсов и инъекции
 В Toothpick инъекции и создание инстенсов всегда выполняется в рамках скоупа.

### Ниъекции в рамках скоупа

Рассмотрим следующий пример
```java
//a class using field and method injections
class Foo {
  @Inject Bar bar;
  @Inject void setQurtz(Qurtz qurtz) {...}
}

//injecting an object in a scope
Toothpick.inject(new Foo(), scope);
```



