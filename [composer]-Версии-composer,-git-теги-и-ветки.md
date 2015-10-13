Информация из статьи [Understand Composer Versions](http://qpleple.com/understand-composer-versions/)

### Версии Composer из тегов git

Каждый тег composer пытается распознать как версию если он подходит под формат semver. В composer это считается основными версиями (не dev). 

### Версии Composer из веток git

Для каждой ветки composer создаёт так называемую `dev`-версию. Если имя ветки есть чтото похожее на версию, например (`1.0`, `v1.x`, `1.2.x`, `v1.1`) то composer преобразует имя ветки к формату semver и добавляет `-dev' в конце.

Примеры:
```
git     composer
------+----------
1.0   | 1.0.x-dev
v1.x  | 1.x.x-dev
1.2.x | 1.2.x-dev
v1.1  | 1.1.x-dev
```

Если имя ветки в `git` не похоже на версию, например ветка  `master`, то composer добавляет префикс `dev-` в начало имени ветки, получится `dev-master`. Префикс 'dev-' зарезервирован в composer. 

### Теги в Git

Сделать тег версию в гит например так:
```
git tag 1.0.0
```

Запушить теги в удалённый репозиторий:
```
git push --tags
```

Удалить/прерименовать теги (на [stackoverflow](http://stackoverflow.com/questions/5195859/push-a-tag-to-a-remote-repository-using-git)):
```
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```
