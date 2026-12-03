# Installation

Mach vorher eine Sicherung deines aktuellen Themes (im Shopify-Admin: Onlineshop, Themes, **Duplizieren**).

## Schritt für Schritt

1. Öffne die Seite [Releases](https://github.com/MichaelGahnDESIGN/MichaThemeV5_Shopify/releases).
2. Lade `MichaThemeV5_Shopify-2.5.1.zip` herunter. Entpacke die Datei nicht.
3. Lade auch `MichaThemeV5_Shopify-2.5.1.zip.sha256` herunter.
4. Prüfe die Datei. Auf dem Mac gibst du im Terminal ein: `shasum -a 256 -c MichaThemeV5_Shopify-2.5.1.zip.sha256`. Es muss `OK` erscheinen.
5. Gehe im Shopify-Admin zu **Onlineshop, Themes**.
6. Klicke auf **Theme hinzufügen, ZIP-Datei hochladen** und wähle die ZIP-Datei.
7. Warte, bis das Theme hochgeladen ist. Klicke auf **Anpassen** und sieh es dir an.
8. Wenn alles passt, klicke auf **Veröffentlichen**.

## Alternative: Shopify CLI

Im Ordner des Repos: `shopify theme push --path theme`

## Wichtig

- Das Theme ist noch nicht in einem echten Shop getestet. Probiere es zuerst in einem Test-Shop.
- Kasse, Danke-Seite und neue Kundenkonten gehören Shopify. Das Theme kann ihr Aussehen nicht ändern.
- Die Glocke braucht zusätzlich die App im Ordner `michatheme-v5-app/`. Mehr dazu in der [README](https://github.com/MichaelGahnDESIGN/MichaThemeV5_Shopify#readme).
