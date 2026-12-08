# tp1-programmation_mobile-armgot

## Étape 2 : explorer le projet

### 1. `AndroidManifest.xml`

Ce fichier est la carte d'identité de l'application : il déclare ses composants (dont les activités), son nom, son icône et ses permissions.

L'activité lancée au démarrage est la balise `<activity>` qui contient un `<intent-filter>` avec :

```xml
<action android:name="android.intent.action.MAIN" />
<category android:name="android.intent.category.LAUNCHER" />
```

### 2. `MainActivity.java`

Ce fichier contient le code de l'écran principal, c'est-à-dire son comportement (ce qui se passe à l'ouverture, au clic, etc.).

La ligne qui le relie au fichier XML est :

```java
setContentView(R.layout.activity_main);
```

### 3. `activity_main.xml`

Ce fichier décrit l'apparence de l'écran : textes, boutons, images et leur disposition.

Le layout racine du modèle de départ est `androidx.constraintlayout.widget.ConstraintLayout`. Après l'étape 4, c'est `LinearLayout`.

### 4. Gradle et `build.gradle.kts`

Gradle est l'outil qui construit l'application : il télécharge les dépendances, compile le code et produit le fichier installable (APK).

La version minimale est `minSdk = 24`, soit Android 7.0.

## Étape 8.4 : cycle de vie

| Action sur l'émulateur | Messages dans Logcat, dans l'ordre |
|---|---|
| Lancer l'application | `onCreate` → `onStart` → `onResume` |
| Appuyer sur le bouton Accueil | `onPause` → `onStop` |
| Revenir dans l'application | `onRestart` → `onStart` → `onResume` |
| Faire pivoter l'écran | `onPause` → `onStop` → `onDestroy` → `onCreate` → `onStart` → `onResume` |

## Étape 8.5 : question de découverte

- **Compteur :** il revient à 0.
- **Champ de saisie :** le prénom reste.
- **Message « Bonjour, … » :** il disparaît.

**Explication :** à la rotation, Android détruit l'activité (`onDestroy`) puis en recrée une nouvelle (`onCreate`). L'attribut `compteur` est donc réinitialisé à 0, et `tvMessage` redevient vide. Le prénom est conservé car Android sauvegarde automatiquement le contenu d'un `EditText` qui possède un `id`, ce qu'il ne fait pas par défaut pour un `TextView`.

