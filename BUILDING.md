# ClaudeBell — Build & Run

Requisiti: macOS 14+, Swift 5.10+

## SDK

Con i Command Line Tools 27.x `swift build` fallisce (`SwiftUIMacros.StateMacro could not be found`): l'SDK 27 trasforma `@State` in una macro, ma il relativo plugin manca. Finché non si installa Xcode o non vengono corretti i Command Line Tools, usare l'SDK 26.5 in ogni terminale in cui si compila:

```bash
export SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX26.5.sdk
```

## Debug (sviluppo)

```bash
swift build
open ClaudeBell.app
```

Il percorso del binario debug dipende dalla versione di SwiftPM: si ottiene con `swift build --show-bin-path`.
L'app bundle `ClaudeBell.app` nella root usa il binario in `Contents/MacOS/ClaudeBell` — la debug build **non** lo aggiorna automaticamente.

Per testare la debug build senza aggiornare il bundle:

```bash
swift build
"$(swift build --show-bin-path)/ClaudeBell"
```

## Release (build locale)

```bash
# 1. (opzionale) Aggiorna versione in Sources/App/AppVersion.swift
# 2. Build release
swift build -c release

# 3. Copia il binario e il changelog nell'app
cp "$(swift build -c release --show-bin-path)/ClaudeBell" ClaudeBell.app/Contents/MacOS/ClaudeBell
cp public/changelog.json ClaudeBell.app/Contents/Resources/changelog.json

# 4. Firma con l'identità stabile (mai ad-hoc) e verifica: deve uscire con 0
codesign --force --deep --sign "ClaudeBell Self-Signed" ClaudeBell.app
codesign --verify --deep --strict ClaudeBell.app

# 5. Crea lo zip (opzionale, per distribuzione manuale; ditto preserva la firma)
ditto -c -k --keepParent ClaudeBell.app ClaudeBell.zip

# 6. Riavvia l'app
pkill -x ClaudeBell; sleep 1; open ClaudeBell.app
```

Per pubblicare una release usare `/publish`, che copre anche versione, changelog e deploy.

## Note

- `swift build` senza `-c release` crea una debug build (più grande, con simboli di debug)
- Il binario in `ClaudeBell.app/Contents/MacOS/` è in `.gitignore`: va rigenerato ad ogni release build
- Il server HTTP in-app gira su `localhost:19485`
