# Morphe Reddit Phone Link Patches

[English](../README.md)

Допълнителен [Morphe](https://morphe.software) пакет с пачове (`.mpp`) за Reddit (`com.reddit.frontpage`), който оправя флаговете на Android нотификациите, така че Microsoft Link to Windows да ги препраща надеждно към Windows 11 Phone Link.

Работи в комбинация с официалните Morphe Patches (например `2.5.0+`) през Expert Mode в Morphe Manager и се допълва с [win11-phonelink-open-in-browser](https://github.com/ilko-nikolov/win11-phonelink-open-in-browser), за да отваря клика върху нотификацията директно в браузъра по подразбиране на Windows.

> [!NOTE]
> Код, написан от ИИ: този проект (reverse engineering, Kotlin пачовете, GitHub Actions автоматизациите и документацията) е написан от изкуствен интелект, разработен и доработен с Gemini 4 Neon (Extra High), под човешко насочване и проверен на реален Android телефон и Windows 11 компютър.

## Защо Reddit нотификациите не излизат в Phone Link

Две отделни ограничения спират Reddit известията да се появяват като Windows 11 банери:

1. Флагът `FLAG_GROUP_SUMMARY` на всяка единична нотификация:
   Push composer-ът на Reddit за Android вика `setGroup(commentId)` и безусловно слага `setGroupSummary(true)` дори когато има само една нотификация без child записи (`originalFlags=AUTO_CANCEL|GROUP_SUMMARY`). Link to Windows на телефона филтрира `GROUP_SUMMARY` контейнерите, за да не дублира групирани известия, и така спира единичните Reddit нотификации още на телефона.
2. Приоритет на канала под прага на Windows Phone Link:
   Reddit създава основния си канал `notifications` с `IMPORTANCE_DEFAULT` (`3`). Windows Phone Link (`PhoneExperienceHost.dll`) изисква `importance >= 4` (`IMPORTANCE_HIGH`), за да покаже Windows банер; всичко с `importance <= 3` остава само във feed-а на Phone Link (`reason: "NotImportant"`).

## Включени пачове

1. `Fix Phone Link notifications` (включен по подразбиране)
   - Подава твърдо `false` (`0`) на `android.app.Notification$Builder.setGroupSummary(boolean)` вътре в `NotificationCompatBuilder.build()`.
   - Премахва `FLAG_GROUP_SUMMARY`, така че Link to Windows изпраща веднага всяка Reddit нотификация към Windows.

2. `High-importance notifications channel` (включен по подразбиране)
   - Променя приоритета при създаването на канала `"notifications"` в `android.app.NotificationChannel.<init>` от `3` (`IMPORTANCE_DEFAULT`) на `4` (`IMPORTANCE_HIGH`).
   - Важи при чиста инсталация. При вече инсталиран Reddit Android пази старите настройки на канала: включи "Banner" (Банер / плаващи известия) в Settings -> Apps -> Reddit -> Notifications -> `Notifications`.

## Съвместимост с нови версии на Reddit

Пакетът декларира `AppTarget(version = null)` (работи за всяка версия на `com.reddit.frontpage`) и не зависи от обфускирани имена на класове, методи или полета. Двата fingerprint-а търсят само стабилни системни Android API методи:

- `Landroid/app/Notification$Builder;->setGroupSummary(Z)Landroid/app/Notification$Builder;`
- низа `"notifications"`, последван от `Landroid/app/NotificationChannel;-><init>(Ljava/lang/String;Ljava/lang/CharSequence;I)V`

Затова при бъдещи версии на Reddit пачът продължава да работи без обновяване, стига Reddit да не смени начина на изграждане на нотификации.

## Инсталиране в Morphe Manager

### Вариант 1: Директно като GitHub източник (препоръчително)

1. Отвори Morphe Manager на телефона и включи Expert Mode в настройките (нужен е за комбиниране на повече от един patch източник).
2. Добави това хранилище като източник:
   - Отвори `https://morphe.software/add-source?github=ilko-nikolov/morphe-reddit-phonelink-patches` от телефона, или
   - Добави ръчно `https://github.com/ilko-nikolov/morphe-reddit-phonelink-patches` в Morphe Manager -> Patch sources.
3. Пачни `com.reddit.frontpage` със стоковия Reddit APK/APKM, като оставиш избраните пачове от официалния Morphe Patches и включиш `Fix Phone Link notifications` от този източник.
4. Обнови приложението (Morphe Manager го подписва със съществуващия ти ключ, без да те разлогва).

### Вариант 2: Локален `.mpp` файл

1. Изтегли `patches-1.0.0.mpp` от [GitHub Releases](https://github.com/ilko-nikolov/morphe-reddit-phonelink-patches/releases).
2. В Morphe Manager (Expert Mode) -> Patch sources -> Add local file -> избери `.mpp` файла.
3. Комбинирай го с официалните Morphe Patches при пачване на Reddit.

## Локален билд

Изисква JDK 17 или JDK 21 (не е нужен Android SDK, тъй като няма Android extension модул):

```powershell
.\gradlew.bat :patches:buildAndroid --no-daemon
```

Резултатът е в `patches/build/libs/patches-1.0.0.mpp` (`Patcher-Version: 2.8.2`, съвместим с Morphe Manager `2.10.2+` и `morphe-desktop`).

## Лиценз

Лицензирано под [GNU General Public License v3.0](../LICENSE).
