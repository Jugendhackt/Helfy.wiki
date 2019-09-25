Diese Anleitung gilt für das `Helfy backend v0.1`

Der Server von Helfy ist im Ordner `backend` zu finden.

# Server vorbereiten
Es wird empfohlen Helfy auf einem LAMP Server zu installieren.
Benötigt werden:
* ein Server (z.B. Apache)
* PHP (Version 7.x)
* Datenbank (MySQL/MariaDB)
* PDO (Bibliothek für PHP)

**Für Debian/Ubuntu/Mint**  
[ubuntuusers.de: Installation von LAMP](https://wiki.ubuntuusers.de/LAMP/) 
  
**Für Arch Linux/Manjaro**  
[archlinux.de: Installation von LAMP](https://wiki.archlinux.de/title/LAMP_Installation)  

# Datenbank anlegen
Nun muss eine Datenbank mit den folgenden Tabellen angelegt werden:
* users
* groups
* chat
* bulletinBoard

**users**
``` mysql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` text NOT NULL,
  `password` text NOT NULL,
  `vname` text NOT NULL,
  `nname` text NOT NULL,
  `email` text NOT NULL,
  `settings` text NOT NULL,
  `notifications` text NOT NULL,
  `verify-email` tinyint(1) NOT NULL,
  `session` text NOT NULL,
  PRIMARY KEY (`id`)
) CHARSET=latin1
```

**groups**
``` mysql
CREATE TABLE `groups` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` text NOT NULL,
  `users` text NOT NULL,
  `admin` text NOT NULL,
  `settings` text NOT NULL,
  `description` text NOT NULL,
  `hash` text NOT NULL,
  PRIMARY KEY (`id`)
) CHARSET=latin1
```


**chat**
``` mysql
CREATE TABLE `chat` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `sender` text NOT NULL,
  `receiver` text NOT NULL,
  `type` text NOT NULL,
  `message` text NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) CHARSET=latin1
```

**bulletinBoard**
``` mysql
CREATE TABLE `bulletinBoard` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `offerUser` text NOT NULL,
  `acceptorUser` text NOT NULL,
  `type` text NOT NULL,
  `settings` text NOT NULL,
  `addressee` text NOT NULL,
  `location` text NOT NULL,
  `additional` text NOT NULL,
  `time` text NOT NULL,
  `hash` text NOT NULL,
  PRIMARY KEY (`id`)
) CHARSET=latin1
```

# Server konfiguieren
Nun muss der Server über die Datei `passwords.php` konfiguiert werden.  
`cp passwords.sample.php passwords.php`  
In der Datei `passwords.php` muss nun eingetrage werden:
* SQL Server (URL)
* SQL Passwort
* SQL Benutzername
* SQL Datenbank
* Helfy Server (URL)
* Helfy Email-Adresse

# Fehlerbehebung
Oftmals bereitet die PHP Bibliothek `PDO` Probleme. Bitte überprüfen Sie, ob diese installiert und in der Datei php.ini aktiviert ist.