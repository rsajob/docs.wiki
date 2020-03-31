Для определения кода клавиш есть программа 
```bash
xev
```


```bash
grep -E "(ctrl|caps):" /usr/share/X11/xkb/rules/base.lst 
```