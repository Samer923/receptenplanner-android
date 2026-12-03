# Receptenplanner (Android)

Android-app om recepten te bekijken en te zoeken, en om een boodschappenlijst bij te houden. Gemaakt voor het vak Mobiele apps aan UCLL.

## Functies

- Lijst met recepten, met zoeken op titel
- Detailscherm per recept
- Boodschappenlijst die lokaal bewaard wordt
- Navigatie met een onderbalk
- Lichte en donkere modus

## Technologie

| Onderdeel | Gebruikt |
|---|---|
| Taal | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Architectuur | MVVM met ViewModel en StateFlow, repository-patroon |
| Dependency injection | Hilt |
| Lokale databank | Room |
| Build | Gradle (Kotlin DSL) |

## Structuur

```
app/src/main/java/com/example/receptenplanner/
├── data/          Room-databank, DAO's en repository-implementaties
├── di/            Hilt-modules
├── models/        Datamodellen en repository-interfaces
├── ui/            Schermen (recepten, detail, boodschappenlijst) en thema
└── viewmodel/     RecipeViewModel
```

## Starten

1. Open het project in Android Studio.
2. Laat Gradle synchroniseren.
3. Start de app op een emulator of toestel.
