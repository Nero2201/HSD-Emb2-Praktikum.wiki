# Anleitung Git </br> Speicherung des eigenen Codes mithilfe von git und GitHub

Git ist ein Tool zum Verwalten und Speichern von Code. Es hat viele Vorteile im Vergleich zu einer üblichen Cloud. Es ermöglicht das Nachverfolgen von Änderungen sowie das Wiederherstellen und Anzeigen alter Versionen verschiedener Code-Abschnitte.

In dieser Anleitung verwenden wir GitHub, um unser Projekt zu speichern. Jedes Projekt wird in einem eigenen **Repository** gespeichert. Ein Repository ist vergleichbar mit einem Ordner.

Das Arbeiten mit privaten Git-Repositories über das Terminal ist eine grundlegende Fähigkeit für viele Entwickler. Diese Anleitung bietet eine umfassende Anleitung, wie man sich anmeldet, ein privates Repository klont und Änderungen hochlädt, indem man die Kommandozeile verwendet.

Es gibt zwei primäre Methoden zur Authentifizierung bei einem privaten Git-Repository: **HTTPS** mit einem `Personal Access Token` und **SSH**.
Wir werden in dieser Anleitung den **HTTPS**-Ansatz verwenden.

## 1 Erste Schritte
### 1.1 Für Benutzer, die nur das Terminal verwenden

#### Git Installation

*Drücke **STRG + ALT + T**, um ein neues Terminal in Ubuntu zu öffnen.*

Führe folgenden Befehl aus, um Git zu installieren:

``` shell
sudo apt install git
```

#### 1 - GitHub-Konto erstellen

Gehe zu [GitHub](https://github.com/) und erstelle ein Konto.

#### 2 - Privates GitHub-Repository erstellen

1. Nachdem du eingeloggt bist, klicke auf das grüne **New**-Symbol im linken Menü

2. Setze den **Repository name** auf etwas, das dein Projekt beschreibt. Zum Beispiel emb2_project

3. Wähle **Private** bei der Option Choose visibility aus.

4. Schließe das Setup mit dem grünen **Create repository**-Button ab

### HTTPS und ein Personal Access Token

Diese Methode ist oft einfacher einzurichten und wird weitgehend unterstützt. Anstelle deines Konto-Passworts verwendest du einen Personal Access Token für bessere Sicherheit.

#### **1. Anmeldung (Authentifizierung)**

Zuerst musst du einen Personal Access Token (PAT) von deinem Git-Hosting-Provider (wie GitHub, GitLab oder Bitbucket) generieren.

**Auf GitHub:**

1. Klicke auf dein Profilbild in der oberen rechten Ecke.
2. Gehe zu deinen **Settings**.
3. Navigiere zu **Developer settings** am unteren Ende des Menüs.
4. Klicke auf **Personal access tokens**.
5. Wähle **Fine-grained tokens** aus und generiere einen neuen Token.
6. Gib deinem Token einen beschreibenden Namen und wähle das Repository aus, das du in diesem Projekt verwenden wirst. Setze das Ablaufdatum auf den 31.01.
7. Klicke auf **Generate token** und kopiere den Token sofort. Du wirst ihn nicht erneut sehen können.

Wenn du deine erste Git-Operation ausführst, die eine Authentifizierung erfordert (wie `git clone` oder `git push`), wirst du nach deinem Benutzernamen und Passwort gefragt.

* **Username:** Gib deinen Git-Hosting-Provider-Benutzernamen ein.
* **Password:** Füge den Personal Access Token ein, den du gerade generiert hast.

Um zu vermeiden, dass du deine Zugangsdaten jedes Mal eingeben musst, kannst du einen Credential Helper konfigurieren, um sie sicher zu speichern.

Bei Verwendung des **cache**-Befehls musst du jedes Mal, wenn du den PC neu startest, einen neuen Token eingeben. Bei Auswahl der **store**-Option wird der Token im Klartext auf deinem Rechner gespeichert, wähle diese Option mit Bedacht!

``` shell
git config --global credential.helper cache
git config --global credential.helper store

```

Setze nun deinen Benutzernamen und deine E-Mail-Adresse in Git mit:

``` shell
git config --global user.name "DEIN_BENUTZERNAME"
git config --global user.email "DEINE_EMAIL_ADRESSE"

```

#### **2. Ein privates Repository klonen**

Um das Repository auf deinen lokalen Rechner zu kopieren, verwende den Befehl `git clone` mit der HTTPS-URL des Repositories.

1. Navigiere zur Repository-Seite auf der Website deines Git-Providers.
2. Klicke auf den "Code"-Button und kopiere die HTTPS-URL.
3. Führe in deinem Terminal folgenden Befehl aus und ersetze `<repository_url>` durch die kopierte URL:

``` shell
git clone <repository_url>
```

4. Wechsle in das neu erstellte Repository-Verzeichnis:

``` shell
cd <repository_name>
```

#### **3. Eine Änderung vornehmen und hochladen**

Nachdem du das Repository geklont hast, kannst du Änderungen an den Dateien vornehmen.

1. Erstelle eine neue Datei oder ändere eine bestehende. Zum Beispiel:

``` shell
echo "Meine erste Änderung" > newfile.txt
```

2. Füge die geänderte Datei zur Staging-Area hinzu:

``` shell
git add newfile.txt
```

Um alle geänderten Dateien hinzuzufügen, kannst du `git add .` verwenden.

3. Committe deine Änderungen mit einer aussagekräftigen Nachricht:

``` shell
git commit -m "Add newfile.txt"
```

4. Pushe deine Änderungen zum Remote-Repository:

``` shell
git push origin <branch_name>
```

Üblicherweise heißt der Haupt-Branch `main` oder `master`.
