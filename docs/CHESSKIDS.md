# ChessKids: guía del fork y plan técnico

ChessKids es una app Android de ajedrez para preadolescentes (10 a 13 años), basada en
[lichess-org/mobile](https://github.com/lichess-org/mobile) (Flutter, licencia GPL-3.0).

## 1. Estado actual (rama `chesskids-base`)

Cambios ya aplicados sobre el código de Lichess:

| Área | Antes | Ahora |
|---|---|---|
| `applicationId` / `namespace` | `org.lichess.mobileV2` | `com.example.chesskids` |
| Paquete Kotlin | `org/lichess/mobileV2` | `com/example/chesskids` |
| Nombre visible | Lichess | ChessKids |
| Esquema URI (login OAuth, widgets) | `org.lichess.mobile://` | `com.example.chesskids://` |
| Almacenamiento seguro | `org.lichess.mobile.secure` | `com.example.chesskids.secure` |
| Firebase | Configuración de Lichess | Eliminada. Los plugins Gradle se aplican solo si existe tu propio `google-services.json` |
| Enlace a Play Store | App de Lichess | `com.example.chesskids` |

Sin cambiar todavía:

- El nombre del paquete Dart (`lichess_mobile`). Cambiarlo toca miles de `import`; conviene
  hacerlo al final, con un reemplazo masivo.
- Íconos, logo y colores (siguen siendo de Lichess, hay que reemplazarlos antes de publicar).
- La parte iOS (`ios/`) mantiene los identificadores de Lichess.
- `lib/firebase_options.dart` aún tiene las claves de Lichess. Se reemplaza en el paso 2.4.

## 2. Pasos para ti

### 2.1 Crear el fork en GitHub

1. Entra a https://github.com/lichess-org/mobile y presiona **Fork** (puedes llamarlo `chesskids`).
2. En una terminal, dentro de la carpeta `D:\Claude\TEMP\chesskids-app`:

```powershell
git remote rename origin upstream
git remote add origin https://github.com/<TU_USUARIO>/chesskids.git
git push -u origin chesskids-base
```

Así `upstream` apunta a Lichess (para traer mejoras) y `origin` a tu fork.
Para actualizar desde Lichess más adelante: `git fetch upstream` y `git merge upstream/main`.

Nota: la carpeta se clonó con `--depth 1` (solo el último commit). Si el `push` reclama por
historial incompleto, ejecuta antes `git fetch --unshallow upstream`.

### 2.2 Instalar herramientas

- Flutter 3.38 o superior (Dart 3.10+): https://docs.flutter.dev/get-started/install/windows
- Android Studio con Android SDK (compileSdk 37) y un emulador o un teléfono con depuración USB.
- Verificar con `flutter doctor`.

### 2.3 Compilar y ejecutar

```powershell
cd D:\Claude\TEMP\chesskids-app
flutter pub get
dart run build_runner build
flutter run -t lib/main_fdroid.dart
```

`lib/main_fdroid.dart` arranca la app sin Firebase, ideal mientras no tengas proyecto propio.
En modo debug la app se conecta a `lichess.dev` (servidor de pruebas). Para usar el servidor real:
`--dart-define=LICHESS_HOST=lichess.org --dart-define=LICHESS_WS_HOST=socket.lichess.org`.

### 2.4 Firebase propio (opcional, para Crashlytics)

1. Crea un proyecto en https://console.firebase.google.com
2. `dart pub global activate flutterfire_cli` y luego `flutterfire configure`
   con el paquete `com.example.chesskids`.
3. Eso regenera `lib/firebase_options.dart` y `android/app/google-services.json`.
   Desde ese momento Gradle vuelve a aplicar los plugins de Firebase.

Importante: las notificaciones push de lichess.org solo llegan a la app oficial. Con un fork,
no recibirás avisos de jugadas de Lichess aunque configures Firebase.

## 3. Qué ya trae la base (y sirve para niños)

| Módulo existente | Ubicación | Uso en ChessKids |
|---|---|---|
| Aprender (niveles tipo "Learn chess" de Lichess) | `lib/src/model/learn`, `lib/src/view/learn` | Base del camino de lecciones |
| Práctica (finales, táctica guiada) | `lib/src/model/practice`, `assets/practice.json` | Lecciones intermedias |
| Puzzles | `lib/src/model/puzzle` | Desafío diario y rachas |
| Entrenamiento de coordenadas | `lib/src/model/coordinate_training` | Minijuego |
| Jugar contra la computadora sin conexión (Stockfish y Maia) | `lib/src/model/offline_computer`, `assets/maia` | Bots por nivel; Maia juega "como humano" |
| Partida en el mismo teléfono | `lib/src/model/over_the_board` | Jugar con amigos o familia |
| Modo niño de la cuenta Lichess | `kidModeProvider` en `account_repository.dart` | Desactiva chat y mensajes en línea |

## 4. Plan del módulo para niños

### Fase 1: identidad y seguridad (2 a 3 semanas)

**Avance (rama `chesskids-base`):** listo lo de pestañas y seguridad; falta la identidad visual.

- Hecho: constante `kChessKids` en `lib/src/constants.dart` (activa por defecto; se desactiva con
  `--dart-define=CHESSKIDS=false` para correr los tests originales de Lichess).
- Hecho: pestañas **Aprender** (inicial), Inicio, Puzzles y Más. Se quitó la pestaña TV.
- Hecho: modo niño forzado: sin chat, mensajes, equipos ni streamers, aunque la cuenta de
  Lichess no lo tenga activado. Se oculta la opción para desactivarlo.
- Hecho: en Inicio no se muestran blog, torneos abiertos ni emparejamiento rápido.
- Hecho: en Más no se muestran la búsqueda de jugadores ni el botón de donación a Lichess.
- Pendiente: ícono, logo, colores y textos propios; renombrar "Inicio" como "Jugar".


- Nuevo ícono, logo, paleta de colores y tipografía amigable. Tablero y piezas por defecto más
  coloridos (ya hay temas en `assets/board-thumbnails`).
- Pestañas reordenadas en `lib/src/tab_navigation.dart` (`enum BottomTab`):
  **Aprender** (pestaña inicial), **Jugar**, **Puzzles**, **Logros**, **Más**.
- Ocultar o quitar: chat, mensajes, equipos, foros/blog, TV y torneos abiertos.
- Forzar el modo niño cuando haya sesión en Lichess (`kidModeProvider`).
- Modo sin cuenta: todo lo de aprender, puzzles y bots debe funcionar sin iniciar sesión.

### Fase 2: camino de aprendizaje gamificado (4 a 6 semanas)

- Mapa de mundos (por ejemplo: Peones, Caballos, Alfiles, Torres, Dama, Rey, Jaque mate,
  Tácticas, Finales), reutilizando `LearnStage`/`LearnLevel` y agregando etapas propias en
  `learn_stages.dart`.
- Estrellas por nivel (ya existe `learn_score.dart`), monedas o insignias.
- Mascota guía con textos cortos y positivos (debe ser un personaje propio).
- Progreso guardado localmente (`learn_progress.dart`), con opción de exportarlo.

### Fase 3: jugar y competir de forma segura (3 a 4 semanas)

- Bots con nombre y personalidad por nivel (Maia 1100 a 1900, Stockfish limitado).
- Rachas de puzzles diarios y desafíos semanales.
- Juego en línea solo contra amigos por código de invitación (desafío directo de Lichess),
  sin emparejamiento abierto con desconocidos.

### Fase 4: publicación (2 semanas)

- Cambiar `com.example.chesskids` por tu identificador definitivo (`com.tuempresa.app`).
- Publicar el código fuente (GPL-3.0 lo exige) y mantener la atribución a Lichess.
- Google Play, programa "Diseñado para familias": política de privacidad, sin anuncios
  personalizados, consentimiento de padres si hay cuentas, y revisión de cumplimiento
  de normas sobre datos de menores (COPPA en EE.UU., GDPR-K en Europa y leyes locales).

## 5. Reglas a respetar

- **Licencia GPL-3.0:** la app completa debe ser de código abierto con la misma licencia.
- **Marca:** no usar el nombre, logo ni íconos de Lichess. Indicar "basada en Lichess Mobile".
- **Política de IA de Lichess** (`AI_POLICY.md`): aplica si envías contribuciones al repo de
  Lichess. Para tu fork no es obligatoria, pero si devuelves mejoras debes declarar el uso de IA.
- **API de Lichess:** respetar sus límites de uso y términos para clientes de terceros.
