Чтобы подключить HollowCore к вашему проекту первым делом скачайте jar версию мода (попробуйте её ещё найти :D) и создайте в папке в вашим проектом папку libs или любую другую, в которой будут лежать разные зависимости.

Теперь найдите файл **build.gradle** и создайте локальный репозиторий указав в нём недавно созданную папку, а также mavenCentral():

Код: `
repositories {
    mavenCentral()
    flatDir {
        dirs 'libs'
    }
}
` (указывается в основном файле **НЕ в разделе buildscript**)

Теперь перейдите в раздел зависимостей (dependencies, также **не** в разделе buildscript, а там где ещё зависимость самого minecraft) и добавьте туда сам мод: 

Код: `implementation fg.deobf('ru.hollowhorizon:hc:<версия>')` (разумеется указывать без символов "<>")
Последняя версия: 1.0

А также несколько зависимостей:
```
implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.7.10'
implementation 'org.jetbrains.kotlin:kotlin-reflect:1.7.10'
implementation 'org.jetbrains:annotations:23.0.0'
```

И наконец плагины:
```
plugins {
    id "org.jetbrains.kotlin.jvm" version "1.7.10"
    id "org.jetbrains.kotlin.plugin.serialization" version "1.7.10"
}
apply plugin: 'kotlin'
```

Сохраните изменения и перезагрузите проект.

Теперь, когда вы подключили HollowCore к вашему моду нужно подключить ваш мод к HollowCore :D
Для этого добавьте аннотацию `@HollowMod("ваш modid")` в главном классе там же где @Mod от Forge, чтобы указать библиотеке, что вы её используете.

Готово, теперь вы можете использовать всё предоставляемое API из мода, а также Kotlin!