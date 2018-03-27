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