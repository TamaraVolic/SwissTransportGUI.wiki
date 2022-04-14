Willkommen zum SwissTransport ÜK Projekt!

# SwissTransport
Tamara Volic | 05/04/22 - 14/04/22

### Inhaltsverzeichnis

## Einleitung
Dokumentation der Applikation SwissTransportGUI für das ÜK Modul-318.
Beim SwissTransport handelt es sich um das Anzeigen verschiedener ÖV-Verbindungen, Karten und auch die Möglichkeit Verbindugen via E-Mail zu teilen.

### Zweck des Dokumentes
Der Zweck des Dokumentes ist es das man sehen kann welche Verschiedenen Schritte es hat so ein Projekt zu programmieren.
In diesem Dokument findet man die verschiedenen User Stories und die passenden Tests.

## Mockups
<img width="556" alt="image" src="https://user-images.githubusercontent.com/69680222/162215836-92872d92-c0a5-4533-8dfe-c3fb60454696.png">
<img width="182" alt="image" src="https://user-images.githubusercontent.com/69680222/162215961-85ec7e05-9acc-4a55-bb77-4ac10f036e85.png">

## Ablaufdiagramm Station Suchen
![image](https://user-images.githubusercontent.com/69680222/162909817-25a042fa-31f9-4f4b-b353-f53b83b22650.png)


## User Stories
| ID | Priorität | Titel |Beschrieb | Abnahmekriterien | Erfüllt |
| ---------- | ----------- | ----------- | ---------- | ----------- | ----------- |
| 1| 1| Verbindungen abfragen | Als Außendienst Mitarbeiter möchte ich die nächsten 4 Verbindungen zwischen Start- und Endstation angezeigt bekommen. | - Die nächsten 4 Verbindungen werden angezeigt <br> - Start- und Endstation können eingegeben werden |:thumbsup:|
| 2| 1| Station Suchen| Als Außendienst Mitarbeiter möchte ich eine Station suchen können.| - Der Stationsname kann eingegeben werden. <br> - Die Station wird angezeigt |:thumbsup:|
| 3| 1 | Abfahrtstafel | Als Außendienst Mitarbeiter möchte ich alle ausgehenden Abfahrten einer Station auf einer Abfahrtstafel anzeigen können. | - Die nächsten Verbindungen werden angezeigt <br> - Es wird in einer Tabellen Form ausgegeben |:thumbsup:|
| 4| 2| Suchvorschläge | Als Außendienst Mitarbeiter möchte ich während dem eintippen Vorschläge bezüglich meiner Eingabe bekommen.| - Bei jedem Buchstaben wird ein Vorschlag angezeigt <br> - Vorschläge werden unter dem Benutzen Textfeld angezeigt |:thumbsdown:|
| 5| 2| Zukünftige Verbindungen | Als Außendienst Mitarbeiter möchte ich bei Eingabe von Datum und Uhrzeit die Verbindungen angezeigt bekommen. | - Ich kann das Datum eingeben <br> - Ich kann die Uhrzeit eingeben <br> - Zukünftige Verbindungen werden angezeigt |:thumbsdown:|
| 6| 3| Station auf Karte | Als Außendienst Mitarbeiter möchte ich auf einer Karte sehen, wo sich die Station befindet. | - Die Karte wird angezeigt |:thumbsdown:|
| 7| 3| Station in der Nähe | Als Außendienst Mitarbeiter möchte ich auf einer Karte Stationen in meiner Nähe sehen. | - Die Stationen in der Nähe werden angezeigt |:thumbsdown:|
| 8| 3| Verbindung Teilen | Als Außendienst Mitarbeiter möchte ich eine Verbindung per Mail teilen können.| - Es wird eine Mail gesendet  |:thumbsdown:|
| 9| 4| Verbindungen wechseln | Als Aussendienst Mitarbeiter möchte ich das Start- und Endziel wechseln können. | - Start- und Endziel werden gewächselt |:thumbsup:|

Wenn Erfüllt: :thumbsup:
Wenn nicht Erfüllt :thumbdown:

Man kann alles mit den Tabs und Pfeilen verfolgen

## Testen
### Testplan

**Abfahrtstafel anzeigen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Timetable wird angeklickt  | - Auf dem Bildschirm wird der "Timetable" Tab angezeigt |  | |
| 2| Stationsname "Luzern" wird eingegeben und Search gedrückt. | Es werden alle Abfahren von Luzern aus angezeigt |  |  |

**Verbindung suchen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Connections wird angeklickt | - Auf dem Bildschirm wird der "Connections" Tab angezeigt |  |  |
| 2| In der "From" ComboBox wird "Zug" eingegeben und in der "To" ComboBox wird "Stans" eigegeben und auf Search gedrückt| - Liste der Verbindungen von Zug auf Stans werden angezeigt | | |
| 3| In der "Form" ComboBox wird Luzern eigegeben und in der "To" ComboBox wird nichts eigegeben und auf Search gedrückt| - Es kommt eine Fehlermeldung das man die Felder vervollständigen sollte.| | |

**Station Nearby Map**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Stations Nearby Map wird angeklickt| - Auf dem Bildschirm wird der "Stations Nearby Map" angezeigt | | |
| 2| Man drückt ohne Text auf den Search Button| - Die Weltkarte wird angezeigt | | |

**Search Nearby Station**

Anforderung: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Search Nearby Station wird angeklickt| - Auf dem Bildschirm wird der "Search Station" angezeigt | |  |
| 2| Es wir im TextFeld "Lausanne" eingegeben und Search gedrückt | - Es werden alle Station in Lausanne angezeigt |  |  |



## Testprotokoll
### Tester:
Volic Tamara, 14.04.2022

**Abfahrtstafel anzeigen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Timetable wird angeklickt  | - Auf dem Bildschirm wird der "Timetable" Tab angezeigt | :white_check_mark:  | |
| 2| Stationsname "Luzern" wird eingegeben und Search gedrückt. | Es werden alle Abfahren von Luzern aus angezeigt | :white_check_mark:  |  |

**Verbindung suchen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Connections wird angeklickt | - Auf dem Bildschirm wird der "Connections" Tab angezeigt | :white_check_mark: |  |
| 2| In der "From" ComboBox wird "Zug" eingegeben und in der "To" ComboBox wird "Stans" eigegeben und auf Search gedrückt| - Liste der Verbindungen von Zug auf Stans werden angezeigt |:white_check_mark: | |
| 3| In der "Form" ComboBox wird Luzern eigegeben und in der "To" ComboBox wird nichts eigegeben und auf Search gedrückt| - Es kommt eine Fehlermeldung das man die Felder vervollständigen sollte.| :white_check_mark: | |

**Station Nearby Map**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Stations Nearby Map wird angeklickt| - Auf dem Bildschirm wird der "Stations Nearby Map" angezeigt | :white_check_mark: | |
| 2| Man drückt ohne Text auf den Search Button| - Die Weltkarte wird angezeigt | :white_check_mark: | |

**Search Station**

Anforderung: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Search Station wird angeklickt| - Auf dem Bildschirm wird der "Search Station" angezeigt | :white_check_mark: |  |
| 2| Es wir im TextFeld "Lausanne" eingegeben und Search gedrückt | - Es werden alle Station in Lausanne angezeigt | :white_check_mark: |  |
## Fehler & Bugs
### Fehler
**MSB3884** <br>
![image](https://user-images.githubusercontent.com/69680222/163334331-c057d27a-f695-40dd-8877-df69f4fb0290.png) <br>
Dieser Fehler wird nach Urs Nussbaumer nicht Bewertet.

| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Title | Title | Title | Title |
| 2| Title | Title | Title | Title |
| 3| Title | Title | Title | Title |
| 4| Title | Title | Title | Title |
| 5| Title | Title | Title | Title |