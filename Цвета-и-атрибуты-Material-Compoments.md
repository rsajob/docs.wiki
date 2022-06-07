
* `colorPrimary` - считается основной цвет приложения, в него обычно красят Toolbar. 

* `colorSurface` - цвет в который красятся поверхности компонентов, используется в качестве background для CardView или Bottom Navigation (если тема `Widget.MaterialComponents.BottomNavigationView`). Также активно исползуется в [Chips](https://material.io/develop/android/components/chip/)

* `scrimBackground` - цвет затенения при показе диалоговых окон. Сейчас пока не используется в библиотеке `material-components`, Но можно это сделать в ручную. Смотрим на [stack-owerflow](https://stackoverflow.com/questions/53572525/scrimbackground-from-theme-materialcomponents-is-not-working)

* `android:colorBackground` - Написано что цвет под скроллируемым контентом, но по факту в коде material-components используется только `BottomSheet` для `backgroundTint`
