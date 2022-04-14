Willkommen zum SwissTransport ÜK Projekt!

# SwissTransport
Tamara Volic | 05/04/22 - 14/04/22

## Einleitung
Dokumentation der Applikation SwissTransportGUI für das ÜK Modul-318.
Beim SwissTransport handelt es sich um das Anzeigen verschiedener ÖV-Verbindungen, Karten und auch die Möglichkeit Verbindugen via E-Mail zu teilen.

### Zweck der Dokumentes
Der Zweck der Dokumentes ist es, dass man sehen kann, welche verschiedenen Schritte es hat so ein Projekt zu programmieren.
In diesem Dokument findet man die verschiedenen User Stories und die passenden Tests.

## Mockups
Das sind meine selbsterstellten Mockups für dieses Projekt. Ich habe die Mockups versucht simple zu designen, damit, falls es Änderungen gibt, es immer noch ähnlich zu meiner Originalidee ist.
<img width="556" alt="image" src="https://user-images.githubusercontent.com/69680222/162215836-92872d92-c0a5-4533-8dfe-c3fb60454696.png">
<img width="182" alt="image" src="https://user-images.githubusercontent.com/69680222/162215961-85ec7e05-9acc-4a55-bb77-4ac10f036e85.png">

## Ablaufdiagramm Verbindung suchen
![image](https://user-images.githubusercontent.com/69680222/163379888-aa088a78-867b-45cd-97c7-77bd5ebc37a2.png)

Die Idee, um die Verbindung zu suchen ist diese:
Man startet das Programm und füllt die beiden ComboBoxes From und To ein. Wenn ein Wert fehlt oder keine Werte in der ComboBox eingeschrieben worden ist, gibt es eine Fehlermeldung aus: "Bitte füllen Sie das erwünschte Start- und Endziel ein", wenn es jedoch befüllt worden ist fragt man, ob die Zeit auch schon eingefügt worden ist. Wenn das auch der Fall ist, sollte man den Search Button bedienen und es dann im Grid ausgeben.


## User Stories
User Stories sind die Wünsche des Benutzers und was diese Wünsche erfüllen.

| ID | Priorität | Titel |Beschrieb | Abnahmekriterien | Erfüllt |
| ---------- | ----------- | ----------- | ---------- | ----------- | ----------- |
| 1| 1| Verbindungen abfragen | Als Außendienstmitarbeiter möchte ich die nächsten 4 Verbindungen zwischen Start- und Endstation angezeigt bekommen. | - Die nächsten 4 Verbindungen werden angezeigt <br> - Start- und Endstation können eingegeben werden |✅|
| 2| 1| Station Suchen| Als Außendienstmitarbeiter möchte ich eine Station suchen können.| - Der Stationsname kann eingegeben werden. <br> - Die Station wird angezeigt |✅|
| 3| 1 | Abfahrtstafel | Als Außendienstmitarbeiter möchte ich alle ausgehenden Abfahrten einer Station auf einer Abfahrtstafel anzeigen können. | - Die nächsten Verbindungen werden angezeigt <br> - Es wird in einer Tabellenform ausgegeben |✅|
| 4| 2| Suchvorschläge | Als Außendienstmitarbeiter möchte ich während dem eintippen Vorschläge bezüglich meiner Eingabe bekommen.| - Bei jedem Buchstaben wird ein Vorschlag angezeigt <br> - Vorschläge werden unter dem Benutzen Textfeld angezeigt |:x:|
| 5| 2| Zukünftige Verbindungen | Als Außendienstmitarbeiter möchte ich bei Eingabe von Datum und Uhrzeit die Verbindungen angezeigt bekommen. | - Ich kann das Datum eingeben <br> - Ich kann die Uhrzeit eingeben <br> - Zukünftige Verbindungen werden angezeigt |:wavy_dash: |
| 6| 3| Station auf Karte | Als Außendienstmitarbeiter möchte ich auf einer Karte sehen, wo sich die Station befindet. | - Die Karte wird angezeigt |:x: Konnte nicht richtig erfüllt werden, jedoch hat es einen Link auf den Button welches zu Google Maps führt.|
| 7| 3| Station in der Nähe | Als Außendienstmitarbeiter möchte ich auf einer Karte Stationen in meiner Nähe sehen. | - Die Stationen in der Nähe werden angezeigt |:x:|
| 8| 3| Verbindung Teilen | Als Außendienstmitarbeiter möchte ich eine Verbindung per Mail teilen können.| - Es wird eine Mail gesendet  | :x: Konnte nicht richtig erfüllt werden, jedoch hat es einen Link auf den Button welches zu GMX führt. |
| 9| 4| Verbindungen wechseln | Als Außendienstmitarbeiter möchte ich das Start- und Endziel wechseln können. | - Start- und Endziel werden gewechselt |✅|

Wenn erfüllt: ✅ <br>
Wenn teilweise erfüllt: :wavy_dash: <br>
Wenn nicht erfüllt: :x:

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

**Map**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Map wird angeklickt| - Auf dem Bildschirm wird die "Map" angezeigt | | |
| 2| Man drückt ohne Text auf den Search Button| - Die Weltkarte wird angezeigt | | |

**Search Station**

Anforderung: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Search Station wird angeklickt| - Auf dem Bildschirm wird der "Search Station" angezeigt | |  |
| 2| Es wir im Textfeld "Lausanne" eingegeben und Search gedrückt | - Es werden alle Station in Lausanne angezeigt |  |  |

## Testprotokoll
### Tester:
Volic Tamara, 14.04.2022

**Abfahrtstafel anzeigen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Timetable wird angeklickt  | - Auf dem Bildschirm wird der "Timetable" Tab angezeigt | ✅  | |
| 2| Stationsname "Luzern" wird eingegeben und Search gedrückt. | Es werden alle Abfahren von Luzern aus angezeigt | ✅  |  |

**Verbindung suchen**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Connections wird angeklickt | - Auf dem Bildschirm wird der "Connections" Tab angezeigt | ✅ |  |
| 2| In der "From" ComboBox wird "Zug" eingegeben und in der "To" ComboBox wird "Stans" eigegeben und auf Search gedrückt| - Liste der Verbindungen von Zug auf Stans werden angezeigt | ✅ | |
| 3| In der "Form" ComboBox wird Luzern eigegeben und in der "To" ComboBox wird nichts eigegeben und auf Search gedrückt| - Es kommt eine Fehlermeldung das man die Felder vervollständigen sollte.| ✅ | |
| 1| Zeit mit dem Suchen eingeben | - Die Tabelle sollte mit der Zeit überstimmen | 〰️ | - Die Zeit kommt von einer MessageBox hoch, jedoch wird es nicht mit den Zeiter übereinstimmen |

**Map**

Anforderungen: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Map wird angeklickt| - Auf dem Bildschirm wird die "Map" angezeigt | ✅ | |
| 2| Man drückt ohne Text auf den Search Button| - Die Weltkarte wird angezeigt | ✅ | |

**Search Station**

Anforderung: Programm gestartet
| Schritt | Aktion | Erwartetes Resultat | Erfüllt | Abweichendes Resultat |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1| Search Station wird angeklickt| - Auf dem Bildschirm wird der "Search Station" angezeigt | ✅ |  |
| 2| Es wir im Textfeld "Lausanne" eingegeben und Search gedrückt | - Es werden alle Station in Lausanne angezeigt | ✅ |  |


## Fehler & Bugs
### Fehler
**MSB3884** <br>
![image](https://user-images.githubusercontent.com/69680222/163334331-c057d27a-f695-40dd-8877-df69f4fb0290.png) <br>
Dieser Fehler wird nach Urs Nussbaumer nicht bewertet.

## Schlussdesign
Das Design wurde sehr ähnlich zu meinem Mockup und wollte es hier teilen:
<img width="429" alt="1" src="https://user-images.githubusercontent.com/69680222/163382895-ece507c4-b507-4e95-a1ca-59d686fdb630.PNG">
<img width="434" alt="2" src="https://user-images.githubusercontent.com/69680222/163382897-9b35c81a-5544-4419-9784-9aa05cbc9ff6.PNG">
<img width="426" alt="3" src="https://user-images.githubusercontent.com/69680222/163382899-69a8641e-70aa-4671-922b-c88db5239d0e.PNG">
<img width="428" alt="4" src="https://user-images.githubusercontent.com/69680222/163382900-1ea4121f-866c-4362-8853-a0eaedcb962a.PNG">

## Installations Anleitung
Anforderungen:
Installation von GitHub-Release Herunterladen

1.) Auf Next klicken
![image](https://user-images.githubusercontent.com/69680222/163399126-796560d7-592f-4223-924d-91a4ac4addf9.png)

2.) Wieder auf Next klicken
![image](https://user-images.githubusercontent.com/69680222/163399311-d754f970-7f8d-4cc8-87d8-420b8a763011.png)

3.) Wieder auf Next
![image](https://user-images.githubusercontent.com/69680222/163399410-167e50cb-cc36-4328-8820-53b0843fdde8.png)

4.) Auf schließen klicken und somit ist die Installation beendet
![image](https://user-images.githubusercontent.com/69680222/163399557-07a774e4-24db-469e-b8a3-4c7bec679acc.png)

5.) Die Applikation kann nun mit Klick auf die Windowstaste unten links und der Suche nach SwissTransportGUI gestartet werden.

## Deinstallation
1.) Zur Deinstallation wird der heruntergeladene Installer nochmals geöffnet und danach Remove SwissTransportGUI ausgewählt.

## Fazit
In dieser ÜK Zeit habe ich bemerkt, das es nicht immer schnell arbeiten muss, wenn es Funktioniert.
Ich habe mich sehr gestresst, was dann zu Fehlern führte und habe dann versucht genauer zu arbeiten.
Dank Urs konnte ich Fragen klären und er hat mir auch verschiedene Tipps gegeben.
Im Großen und Ganzen bin ich "Okay zufrieden" mit meinem Projekt, da ich das Projekt schon gerne fertig geschafft hätte.
Für diesen Schritt werde ich vielleicht noch eine Weile zu Hause daran arbeiten.

Ich fand diesen ÜK am interessantesten da wir alle das gleiche Projekt hatten, man sah auch wie verschieden man das Design machen kann oder auch den Code, verbessern und erleichtern kann.

Tipp: Wenn man einen Fehler hat sollte man sich überlegen ob man es verändert hat, bevor man fragt und sagt "Nein".. Stellt sich Raus, ich habe wirklich etwas verändert.