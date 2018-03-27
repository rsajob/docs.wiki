Дока: https://bumptech.github.io/glide/

### Загрузка и остановка:

```
Glide.with(fragment).load(myUrl).into(imageView);
```

Для отмены загрузки:
```
Glide.with(fragment).clear(imageView);
```

Но этого делать не обязательно, если в `Glide.with()` был передан правильный контекст. Glide следит за жизненным циклом и отменяет все загрузки когда fragment или activity уничтожаются. 

### API

Все запросы к библиотеке идут через вызовы статического класс `Glide.`. Тут используется кодогенерация. можно расширять этот статический класс своими методами, [подробнее в доке](http://bumptech.github.io/glide/doc/generatedapi.html)

Важно то что нужно создать свой GlideModule

```
@GlideModule
public final class MyAppGlideModule extends AppGlideModule {}
```
и потом вместо `Glide.with()` использовать `GlideApp.with()`


