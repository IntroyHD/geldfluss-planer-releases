# Geldfluss-Planer — Releases

Dieses Repository enthält **ausschließlich die fertigen Programmpakete** des
Geldfluss-Planers. Der Quellcode liegt in einem separaten, privaten Repository.

## Installation

Die aktuelle Version findest du unter [Releases](../../releases/latest):

| Datei | Wofür |
|---|---|
| `GeldflussPlaner-win-Setup.exe` | **Installation** — richtet die App für dein Benutzerkonto ein, ohne Administratorrechte |
| `GeldflussPlaner-win-Portable.zip` | Portable Variante ohne Installation |
| `*.nupkg`, `releases.win.json`, `RELEASES` | Update-Feed — wird von der App selbst verwendet, kein manueller Download nötig |

## Updates

Die installierte App sucht selbst nach neuen Versionen und lädt nur die
Unterschiede (typisch wenige hundert Kilobyte statt 40 MB). Ein Update
ersetzt **nur die Programmdateien**. Deine Daten liegen getrennt davon in

```
%APPDATA%\Geldfluss-Planer\
```

und werden dabei nicht angefasst.

### Wenn die Updatesuche fehlschlägt

Virenscanner mit HTTPS-Prüfung (Avast, AVG, Kaspersky, ESET) brechen die
gesicherte Verbindung auf und legen ein eigenes Zertifikat vor, das die
Updateprüfung nicht akzeptiert. Die App sagt dir das:

> Einstellungen → „Über diese Version" → **Ursache ermitteln**

Abhilfe: den Geldfluss-Planer im Virenscanner von der HTTPS-Prüfung ausnehmen
— oder die neue Version einmalig von Hand installieren. Deine Daten sind davon
nicht betroffen.

## Hinweis

Der Geldfluss-Planer dient der persönlichen Finanzplanung und der
Visualisierung eigener Daten. Er stellt **keine** Finanz-, Anlage- oder
Steuerberatung dar. Alle Daten bleiben lokal auf deinem Gerät.
