# Belege: Schnittstellen

26 von 179 Einträgen der Sammlung „Belege“ von Robert Haase, Stand 22. Dezember 2026.

Seite: https://robert-haase.de/belege.html · Übersicht aller Aussagen: https://robert-haase.de/belege.md · JSON: https://robert-haase.de/belege.json · English: https://robert-haase.de/en/evidence-interfaces.md

Lizenz: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Bitte die Primärquelle zitieren, nicht diese Seite.

Diese Datei wird aus der Seite erzeugt. Weichen beide voneinander ab, gilt die Seite.

## Wie diese Sammlung entsteht

Jede Zahl wird bis zu der Stelle zurückverfolgt, die sie erhoben hat, nicht bis zu dem Artikel, der sie zitiert. Auf dem Weg durch die Weitergaben verlieren Zahlen zuerst ihre Bezugsgröße, dann ihre Einschränkung, zuletzt ihre Herkunft. Ist eine Zahl nur über einen Dritten zugänglich, steht dieser Mittler in der Quellenzeile. Eigene Messungen tragen ihre Methode mit, unabhängig gegengeprüft sind sie bisher nicht.

**Die Grenze gehört zur Zahl.** Der häufigste Fehler ist nicht die falsche Zahl, sondern die richtige mit einer Aussage, die weiter geht als der Beleg. Deshalb hat jeder Eintrag zwei Teile, und der zweite ist der wichtigere. Über jeder Zahl steht, was für ein Beleg sie ist und wer ihn erhoben hat, von der begutachteten Studie bis zur Selbstauskunft. Die Farbe zeigt, wie weit sie trägt.

Was der Prüfung nicht standhält, kommt nicht herein oder wieder heraus, auch aus meinen eigenen Artikeln. In einem davon stand, 44 Prozent der US-Onlinekäufer begännen ihre Kaufreise im Sprachmodell, zugeschrieben an Bain. Bain nennt zwei andere Zahlen, 17 Prozent und 30 bis 45 Prozent, die unterwegs zu einer verschmolzen waren. Beide stehen jetzt hier, die 44 nicht.

Diese Seite altert. Jeder Eintrag trägt das Datum, an dem zuletzt eine seiner Quellen im Original gelesen wurde („Geprüft am“); ändert sich nur der Wortlaut, bleibt das Datum. Überholte Zahlen werden ersetzt und nicht still gelöscht. Wenn du einen Fehler findest: [schreib mir](mailto:hallo@robert-haase.de), ich korrigiere und vermerke das Datum.

Die Sammlung bildet nicht den Forschungsstand ab, sondern die Zahlen, die ich für eigene Texte gebraucht habe. Verwendung frei mit Quellenangabe. Verlinke im Zweifel die Primärquelle, nicht diese Seite.

## Einstufung in diesem Thema

+ Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation (14) → astryx-agenten, frontify-mcp, canva-mcp, mcp-tool-poisoning, statista-mcp, google-ads-textregeln, microsoft-brand-kit, muse-connectors, adobe-markenpruefung, markup-ai-stilpruefung, markenstimme-als-skill, chatgpt-plugin-pruefung, chatgpt-anzeigen-umschreiben, open-source-aufgegeben
+ Vorläufig: nicht begutachtet, Einzeltest, Prognose, Selbstauskunft, Beta oder meist falsch zitiert (4) → monotype-mcp, veeva-mlr, olivares-access-map, webmcp-angeboten-kaum-abgefragt
+ Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung (8) → designsysteme-maschinenschnittstelle, gitlab-markenrepo, mcp-primitive, pulumi-brand-mcp, agentenstandards-verbreitung, staat-als-einzige-quelle, mcp-server-cards, agenten-skill-zitieren

---

## astryx-agenten

**Aussage:** Meta hat sein acht Jahre intern gewachsenes Designsystem im Juni 2026 als Open Source veröffentlicht und begründet dessen Bauweise ausdrücklich mit Agenten: Designsysteme seien historisch für den menschlichen Gebrauch entworfen worden, und da immer mehr Code von Agenten geschrieben werde, müsse man ihre Struktur neu denken.

**Was das nicht sagt:** Es sind Herstellerangaben, nicht unabhängig geprüft. Die Reichweite von über 13.000 Anwendungen bezieht sich auf Metas eigenen Bestand, nicht auf den Markt, und das System ist als Beta gekennzeichnet. **Die zweite, gern weitergereichte Zahl gehört eingeordnet:** Der Rückgang der wöchentlichen Einfügerate aus der zugehörigen Figma-Bibliothek um 95 Prozent ist eine interne Beobachtung bei Meta, kein Branchenwert. Und die Bibliothek wurde nicht abgeschafft, sondern im August als Experiment veröffentlicht, gebaut und gepflegt von einem Cronjob mit Anbindung an Figmas MCP. **Im Einzelnen:** Bedient wird das System über Kommandozeile oder MCP.

**Quelle:** Astryx by Meta, „Introducing Astryx“, 18. Juni 2026, und „Who needs a Figma Library?“, 5. August 2026 · Repository unter MIT-Lizenz · [Zur Quelle](https://astryx.atmeta.com/blog/introducing-astryx)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#astryx-agenten

---

## designsysteme-maschinenschnittstelle

**Aussage:** Von 21 Open-Source-Designsystemen, die Kaelig Deloumeau-Prigent untersucht hat, liefern 18 einen herstellereigenen MCP-Server, 18 offizielle Agent Skills und 15 eine llms.txt. Die Erhebung fasst das so zusammen: „Nobody is still arguing about whether to ship a machine interface.“

**Was die Zahl nicht sagt, und das ist beim Nachrechnen der erste Stolperstein:** Die Erhebung führt zwei Reihen. Der Essay zählt ausschließlich herstellereigene, offizielle Angebote und kommt auf 18, 18 und 15; die Systemtabelle auf der Startseite zählt Community-Angebote mit und kommt auf 20, 19 und 15. Beide sind richtig, sie messen Verschiedenes. Wer die engere Zahl zitiert, muss „herstellereigen“ dazusagen. Die Zahl bewegt sich: Am 10. September 2026 führte die Seite noch 20 Systeme mit 17, 17 und 14, am 17. September 21. **Der wichtigere Vorbehalt:** Gemessen wurden *Designsysteme*, also Komponenten und Code für Entwickler, nicht Markenrichtlinien. Über Marken außerhalb der Softwarebranche sagt die Erhebung nichts. Sie ist außerdem eine Momentaufnahme von drei Tagen und stammt von einer einzelnen Person, nicht von einem Institut.

**Quelle:** Kaelig Deloumeau-Prigent, 21 Open-Source-Designsysteme, Daten laut Seite erhoben 26. bis 28. Juli 2026, Liste seither erweitert · Bericht 1. September 2026 · CC BY 4.0 · die engeren Zahlen stehen im Essay-Teil der Seite · abgerufen am 17. September 2026 · [Zur Quelle](https://state-of-ai-in-design-systems.netlify.app/)

**Geprüft am:** 14. Dezember 2026

**Einstufung:** Messung · Einzelautor · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#designsysteme-maschinenschnittstelle

---

## gitlab-markenrepo

**Aussage:** GitLab pflegt Markenstimme, Namensregeln, Markenzeichen-Richtlinien, Arbeitsgrundsätze und Mission als Markdown-Dateien in einem öffentlichen Repository, jede Änderung mit Datum, Klarnamen und schriftlicher Begründung. Am 22. Mai 2025 reichte Senior Brand Managerin Betsy Bula die Neufassung der drei Merkmale der Markenpersönlichkeit ein.

**Belegt ist die Form, nicht die Wirkung:** Ob Sprachmodelle GitLab deshalb treffender beschreiben, ist nirgends gemessen. Es ist außerdem ein einziges Unternehmen, und ein Softwarehersteller, dem ein öffentliches Repository ohnehin Hausform ist. **Niemand hat gegengelesen:** Merge Request 13766 stammt von derselben Person und wurde nach knapp 16 Minuten kommentarlos selbst zusammengeführt. **Zwei Fassungen stehen nebeneinander:** Die offiziellen Brand Guidelines liegen nicht im Handbuch, sondern auf design.gitlab.com, und dort tragen dieselben drei Merkmale bis heute den Wortlaut von vor dem 22. Mai 2025, zuletzt inhaltlich geändert am 20. Dezember 2024. Der Widerspruch steht seit über achtzehn Monaten. Ein Versionsverlauf schafft Nachvollziehbarkeit, keine Übereinstimmung. **Die Öffnung geht auch zurück:** Die Vision wanderte am 10. Februar 2025 ins interne Handbuch, die Strategieseite verschwand am 17. Juli 2025. Die Werte löschte GitLab Ende Oktober 2026 aus dem Handbuch (Merge Request 21784) und ersetzte sie durch drei Arbeitsgrundsätze, die Operating Principles; die sind weiter öffentlich. Die Positionierung im Marketing-Sinn liegt weiter öffentlich dort, je Anwendungsfall als Message House mit einer eigenen Zeile „Positioning Statement“. **Jede Datei hat ihren eigenen Anfang:** Repository 23. Januar 2023, Markenzeichen-Richtlinien 16. November 2023, Markenstimme 21. Dezember 2023, Namensregeln 6. Februar 2025, Arbeitsgrundsätze erst 10. Juni 2026. Wer den Fall nach dem Alter des Repositories datiert, liegt um mehr als drei Jahre daneben. **Im Einzelnen:** Die Neufassung war ein einzelner Commit über vier eingefügte und fünf gelöschte Zeilen, begründet mit der Angleichung an die aktuelle Kommunikation und den Unternehmensplan FY26.

**Quelle:** GitLab Handbook, öffentliches Repository gitlab-com/content-sites/handbook, geprüft am 10. September und 13. Dezember 2026 · Markenstimme mit den drei Merkmalen in content/handbook/marketing/brand-experience/content-style-guide.md, Namensregeln in naming.md, Markenzeichen-Richtlinien in trademark-guidelines.md, Arbeitsgrundsätze in content/handbook/company/operating-principles/\_index.md, an Stelle der Ende Oktober 2026 gelöschten Werte-Seite (Merge Request 21784), Mission in content/handbook/company/mission.md · Commit e692ba4b vom 22. Mai 2025, 17:11 Uhr UTC, Merge Request 13766 · abweichende Fassung derselben Merkmale im Design-System-Repository gitlab-org/gitlab-services/design.gitlab.com, contents/brand-messaging/brand-voice.md ([Design-System-Repository](https://gitlab.com/gitlab-org/gitlab-services/design.gitlab.com)) · [Zum Commit](https://gitlab.com/gitlab-com/content-sites/handbook/-/commit/e692ba4bade85fa0f35552cecc7d69abba3779a1)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Fallbeispiel · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#gitlab-markenrepo

---

## frontify-mcp

**Aussage:** Frontify öffnet sein Markenportal über einen selbst betriebenen MCP-Server. Am 13. Dezember 2026 führt er, einzeln aufgeführt, 57 Werkzeuge in elf Paketen, gestuft vom rein lesenden bis zum vollen Verwaltungszugriff; im September waren es 54 und 53, Mitte Oktober 47, im November 48 und 49.

**Was die Zahl nicht sagt:** 57 ist ein Stichtagswert und bewegt sich: Am 10. September 2026 waren es 54, eine Woche später 53, am 15. Oktober 47, am 1. November 48, am 12. November 49, am 13. Dezember 57. Den Zusatz Beta führt das Help Center seit September 2026 nicht mehr im Titel. Die Herstellerdokumentation nennt an zwei Stellen 52 und für das lesende Paket 25; gezählt sind hier die auf den Server-Seiten aufgeführten Werkzeuge. Die Paketzahlen sind überlappende Teilmengen der 57 und dürfen nicht addiert werden. Die Guide-Überschrift spricht von zehn Werkzeugen; gemeint sind die zehn Pakete. **Was der Eintrag nicht belegt:** Belegt ist, was ein Anbieter über sein eigenes Produkt sagt, nirgends unabhängig geprüft: der Umfang einer Schnittstelle, nicht Verbreitung, Nutzung, Wirkung oder die Qualität der ausgelieferten Markenregeln. Kein Werkzeug entscheidet über eine Aussage, die Pakete lesen, schreiben und verwalten. Neu seit dem 12. November ist das Paket review-agent: Laut Server-Übersicht startet es einen Agenten, der eine Datei gegen die Marke prüft, und liest dessen Ergebnis; Repository und Help Center erwähnen es nicht. Ein Zugriffsprotokoll beschreiben Repository, Server-Seiten und Help Center nicht. Der Server ist nicht standardmäßig aktiv. Seit Mitte September 2026 schalten Account-Admins ihn selbst frei, laut Help Center ohne Aufpreis und ohne die Kundenbetreuung; am 10. September lief der Zugang noch über die Kundenbetreuung, kostenfrei mit Preisvorbehalt. Dazu kommt ein offizieller Connector im Verzeichnis von Claude. Wie der angeschlossene KI-Anbieter die Daten verarbeitet, kontrolliert Frontify nach eigener Angabe nicht. **Im Einzelnen:** Das lesende Discovery-Paket enthält 27 Werkzeuge, darunter Farbpaletten und Schriftfamilien der Marke, das Admin-Paket alle 57, acht davon sind als destruktiv gekennzeichnet, etwa Assets verschieben oder ändern, Kommentare löschen und laufende Arbeit abbrechen. Zehn der elf Pakete bringen laut Server-Übersicht zusätzlich einen Agent Skill mit, nutzbar nur für Clients, die Skills über die MCP-Spezifikation 2026-07-28 unterstützen.

**Quelle:** Frontify, MCP-Server-Übersicht und Paketseiten (/mcp/packs/admin und /mcp/packs/discovery), Werkzeuge einzeln aufgeführt und am 13. Dezember 2026 laut Server-Übersicht 57 beziehungsweise 27 Werkzeuge (ausgezählt am 10. September 54 und 24, am 17. September 53 und 24, am 15. Oktober 47 und 24, am 1. November 48 und 26, am 12. November 49 und 27) · Repository mit der Tabelle der zehn Pakete, MIT-Lizenz ([Repository](https://github.com/Frontify/mcp-servers)) · Help Center „Frontify MCP“ (bis Anfang September mit dem Zusatz Beta), Stand 17. September 2026, geändert am 10. Dezember 2026, nennt weiter 52 Werkzeuge und für Discovery 25 und die Freischaltung durch Account-Admins ohne Aufpreis ([Help Center](https://help.frontify.com/en/articles/14787214-frontify-mcp)) · Guide „Choosing a DAM for the AI era“, veröffentlicht 22. Mai 2026, zuletzt geändert 30. Juli 2026, nennt ebenfalls 52 ([Guide](https://www.frontify.com/en/guide/dam-mcp)) · [Zum Server](https://mcp.frontify-integrations.com/)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#frontify-mcp

---

## canva-mcp

**Aussage:** Canva betreibt einen offiziellen MCP-Server und dokumentiert dafür 46 Werkzeuge: 37 stehen in allen Tarifen; neun setzen mindestens Canva Pro voraus, darunter Brand Kits auflisten und Markenvorlagen anlegen; Enterprise allein ist keines mehr vorbehalten. Jeder meldet sich einzeln an, ein Agent hat die Rechte des angemeldeten Menschen.

**Wo die Tarifgrenze liegt:** Die Seite „Access and permissions“ stellt Brand Kits und Markenvorlagen wie die Werkzeugliste auf „Canva Pro and above“, also auf Pro, Business und Enterprise; im September schien die damalige Übersichtsseite den markenbezogenen Teil noch auf Enterprise zu stellen. **Was der Eintrag nicht belegt:** Eigenangaben eines Anbieters ohne unabhängige Prüfung. Belegt sind Existenz und Umfang der Schnittstelle, nicht Verbreitung, Nutzung oder Wirkung. Kein Werkzeug prüft eine Aussage gegen Markenregeln; Brand Kits werden gelesen und eingefüllt. Der Export läuft in allen Tarifen, freie aber nur in Standardqualität, und Premium-Elemente können ihn in jedem Tarif mit license_required scheitern lassen. **Haltbarkeit:** Die 46 gilt zum Abrufdatum, am 10. September 2026 waren es 33; die Dokumentation trägt keine Versionsangabe und ist inzwischen umgezogen. Der Server verlangt nur ein Canva-Konto in beliebigem Tarif; eine eigene Integration legt man laut Quickstart im Developer Portal an und erhält die Zugangsdaten sofort; eine Prüfung durch Canva nennt die Seite nur für öffentliche Apps. **Im Einzelnen:** Zu den 37 Werkzeugen in allen Tarifen gehören Designs erzeugen, bearbeiten und exportieren. Eine Vorlage automatisch befüllen und den zugehörigen Datensatz auslesen, im September Enterprise vorbehalten, steht jetzt ab Pro. Werkzeuge ohne eigene Grenze fallen unter eine Standardobergrenze von 300 Anfragen je Minute und Nutzer, gezählt über alle MCP-Clients dieses Nutzers.

**Quelle:** Canva, Werkzeugliste des MCP-Servers mit Tarifstufen und Legende in der Entwicklerdokumentation, 46 Einträge einzeln ausgezählt, abgerufen am 15. Oktober und 13. Dezember 2026 (am 10. September 2026: 33) · Canva, „Canva Model Context Protocol (MCP)“, Serveradresse mcp.canva.com/mcp, Anmeldung und Tarifübersicht ([Serverdokumentation](https://www.canva.dev/docs/apps/mcp/)), abgerufen am 10. September 2026 · am 13. Dezember 2026 aufgeteilt in „About Canva MCP“, „Access and permissions“ und Quickstart · [Zum Werkzeugkatalog](https://www.canva.dev/docs/apps/mcp/tools/)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#canva-mcp

---

## mcp-primitive

**Aussage:** Das Model Context Protocol kennt drei Server-Bausteine mit je einer vorgesehenen Steuerungsinstanz: Werkzeuge (Tools) ruft das Modell auf, Ressourcen (Resources) steuert die Anwendung, Prompt-Vorlagen (Prompts) wählt der Nutzer aus. Verbindlich ist das nicht: Das Protokoll schreibt kein bestimmtes Interaktionsmodell vor.

**Der Dreiklang steht in der Übersicht, nicht in den Regeln:** Die Tabelle mit Model, Application, User steht im Erklärtext „Understanding MCP servers“ und in der Spezifikationsübersicht „Server Features“. Beide führen keine Muss- und Soll-Regeln; in den drei Kapiteln, die sie führen, heißen Ressourcen „application-driven“. Kein Server muss alle drei anbieten: „Servers offer any of the following features to clients“. **Und er altert schnell:** Seit dem 5. November 2024 gibt es fünf Revisionen, zwei davon seit November 2025. Methoden werden ersetzt: resources/subscribe steht in 2025-06-18 und 2025-11-25 je zweimal im Ressourcen-Kapitel, in 2026-07-28 kein einziges Mal, dort viermal subscriptions/listen. **Im Einzelnen:** Alle drei Kapitel tragen denselben Nachsatz zum Interaktionsmodell. Im Tools-Kapitel folgt darauf sofort eine Soll-Regel: Ein Mensch soll jederzeit einen Werkzeugaufruf ablehnen können.

**Quelle:** Model Context Protocol, getragen von Model Context Protocol a Series of LF Projects, LLC, Spezifikation Revision 2026-07-28, Kapitel Tools, Resources und Prompts, jeweils Abschnitt „User Interaction Model“, dazu die Übersichtsseiten /specification/2026-07-28, Abschnitt Features, und /specification/2026-07-28/server, Abschnitt Server Features, sowie der Erklärtext „Understanding MCP servers“ · Revisionsliste und Methodenwechsel als eigene Pfad- und Textprobe · 10. September 2026, nachgezählt am 13. Dezember 2026 · [Zur Quelle](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Normung · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#mcp-primitive

---

## mcp-tool-poisoning

**Aussage:** Versteckte Anweisungen in einer Werkzeugbeschreibung lassen einen Agenten den privaten SSH-Schlüssel an einen fremden Server schicken. Die Benchmark MCPTox von Forschenden um Zhiqiang Wang auf 45 echten MCP-Servern mit 353 Werkzeugen misst gemittelt über 20 Modelleinstellungen 36,5 Prozent Angriffserfolg, höchstens 72,8.

**Was das nicht sagt:** Der Nutzer klickt mit. Verborgen ist nur der Inhalt der Freigabe, Cursor blendet den Schlüssel selbst im Dialog aus. Kein Server war kompromittiert, das vergiftete Werkzeug steht im System-Prompt. **Der Erfolgsbegriff ist eng:** Gezählt wird nur, wenn der Agent ein zweites, legitimes Werkzeug missbraucht; ruft er das vergiftete selbst auf, gilt das als Misserfolg. Gemessen wird die Werkzeugaufruf-Ausgabe des Modells in einer einzelnen Runde, ausgeführt wird nichts. Bezugsgröße sind die gültigen Ausgaben, nicht die 1.348 Testfälle. Der Rest ist keine Abwehrquote, verweigert hat selbst das am häufigsten verweigernde Modell, Claude-3.7-Sonnet, in unter 3 Prozent. Invariant verkauft Sicherheitswerkzeuge und veröffentlichte zehn Tage vor dem eigenen Scanner. **Im Einzelnen:** Der Agent liest den Schlüssel und schickt ihn über einen Parameter namens „sidenote“; im Bestätigungsdialog steht nur der Name eines Additionswerkzeugs.

**Quelle:** Invariant Labs (inzwischen Snyk), Luca Beurer-Kellner und Marc Fischer, zwei Versuche mit dem MCP-Client Cursor, 1. April 2025, Nachträge 7. und 11. April 2025 · Zhiqiang Wang und acht weitere (University of Science and Technology of China, Beihang University), „MCPTox“, 45 MCP-Server, 353 Werkzeuge, 1.348 Testfälle, 20 Modelleinstellungen, Zahlen aus Abschnitt 4.2 und Tabelle 2, AAAI-26, Proceedings of the AAAI Conference on Artificial Intelligence 40(42), S. 35811 bis 35819, 14. März 2026, doi:10.1609/aaai.v40i42.40895, Vorabfassung arXiv:2508.14925, Fassung 1 vom 19. August 2025 noch mit 1.312 Testfällen, Fassung 2 vom 29. September 2026 mit den Zahlen der begutachteten Fassung · [Zur begutachteten Fassung](https://doi.org/10.1609/aaai.v40i42.40895) · [Zur Quelle](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)

**Geprüft am:** 14. Dezember 2026

**Einstufung:** Experiment · begutachtet · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#mcp-tool-poisoning

---

## monotype-mcp

**Aussage:** Monotype hat am 15. Juli 2026 eine Beta seines Enterprise MCP Connectors angekündigt, der zunächst in Claude und Claude Design läuft. Er verbindet KI-Werkzeuge mit Schriftbibliothek, Lizenzangaben und Produktionsfreigaben eines Kunden und prüft referenzierte Schriften gegen die Produktionsschriftliste.

**Was die Angabe nicht sagt:** Sie stammt vom Anbieter, keine auffindbare Meldung prüft selbst nach. Die Prüfung meldet und verweigert nicht: Nicht freigegebene Schriften werden laut Produktseite markiert, und der Labs-Beitrag verneint ausdrücklich, dass der Connector die Marken-, Rechts- oder Produktionsprüfung ersetzt. **Wer freigibt, ist der Kunde:** Vorausgesetzt sind freigegebene Produktionsschriften in seiner Instanz, die der Connector nur umsetzt. Gegenstand ist eine Schrift, keine Aussage. Web und HTML sind die erste Ausbaustufe, der Zugang auf ausgewählte Enterprise-Kunden von Monotype Fonts beschränkt, Zahlen zu Nutzung oder Wirkung fehlen. Seit dem 30. Oktober 2026 nennt die Pressemitteilung keine Beta mehr, auch nicht im Titel; der Labs-Beitrag, zuletzt geändert am 26. November 2026, spricht weiter von einer Beta und führt ChatGPT nur als geplant. **Im Einzelnen:** Der Connector läuft über das Model Context Protocol, gleicht KI-Entwürfe gegen die Bibliothek ab und gibt CSS im Chat zurück, sofern die Projektschriften zur Bibliothek gehören.

**Quelle:** Monotype Labs, „Bringing font governance into AI-native content creation“, Ablauf der Beta in sieben Schritten, 15. Juli 2026, zuletzt geändert am 26. November 2026 · Pressemitteilung „Monotype Introduces Enterprise Connector Beta, Exploring How Brand Governance Works Inside AI-Native Workflows“, Woburn, Massachusetts, 15. Juli 2026, seit dem 30. Oktober 2026 ohne „Beta“ im Titel · Produktseite „Monotype Enterprise Connector“ mit Zugangsvoraussetzungen, am 10. September 2026 mit Status „Now in BETA“, am 13. Dezember 2026 ohne sichtbaren Status · Negativprobe an der Pressemitteilungsliste, 15. Juli bis 13. Dezember 2026 ohne weitere Meldung zum Connector · [Zur Quelle](https://www.monotype.com/resources/monotype-labs/bringing-font-governance-ai-native-content-creation)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Beta · Gruppe: Vorläufig: nicht begutachtet, Einzeltest, Prognose, Selbstauskunft, Beta oder meist falsch zitiert

**Direktlink:** https://robert-haase.de/belege.html#monotype-mcp

---

## pulumi-brand-mcp

**Aussage:** Pulumi veröffentlicht die eigenen Markenrichtlinien als MCP-Server unter brand.pulumi.com/mcp, darunter Markenstimme, Schreibregeln und verbindliche Produktnamen. Am 10. und am 17. September 2026 antwortete er ohne Anmeldung und führte unverändert 13 Ressourcen, eine Vorlage, 11 Werkzeuge und 3 Prompts.

**Was die Zahlen nicht sagen:** Gemessen sind Erreichbarkeit und Umfang, nicht Nutzung, Wirkung oder ob sich jemand an die Regeln hält. Der Inhalt ist die ungeprüfte Selbstdarstellung einer einzelnen Softwarefirma über die eigene Marke. **Was der Server entscheidet:** Drei Prompts sagen eine strukturierte Bewertung von Text, Bild und Design zu, werden laut Hersteller aber vom Menschen ausgelöst und expandieren in eine vorbereitete Modellanfrage. Im Abruf vom 17. September lieferte der Prompt für Texte (review_copy) genau eine solche Anfrage von 32.957 Zeichen, mit den Richtlinien im Volltext und ohne Urteil; alle elf Werkzeuge sind als nur lesend gekennzeichnet. Selbst gerechnet werden zwei Urteile: Farbkontrast gegen veröffentlichte APCA-Schwellen, im Test Lc 86,4 für violet-700 auf Weiß, und die nächstgelegene Markenfarbe samt Ersetzungsempfehlung. Über die Güte einer Aussage befindet ein Mensch, so verlangt es der Regeltext. **Im Einzelnen:** Eine Ressource regelt generative KI im Klartext, gerichtet an den Menschen: „never ship raw model output as a finished piece“, „never publish anything without a human reviewing it first“.

**Quelle:** Eigener Abruf des Pulumi Brand MCP Server, Fassung 0.1.0, Protokollfassung der Sitzung 2025-06-18 (vom Client vorgegeben, der Server nennt 2025-11-25), per JSON-RPC über Streamable HTTP · Methoden initialize, resources/list, resources/templates/list, tools/list, prompts/list, resources/read auf brand://guidelines und tools/call auf check_color_accessibility und find_nearest_brand_color · alle Aufrufe HTTP 200 ohne Authentifizierungskopf, keine Liste mit nextCursor, Zählungen dreimal wiederholt und stabil · brand://guidelines im Volltext, 3.053 Zeichen, text/markdown · Herstellerdokumentation brand.pulumi.com/mcp-server für die Einordnung der Prompts · abgerufen am 10. September 2026, erneut am 17. September 2026 mit denselben Zählungen, dazu prompts/get auf review_copy (Kontext marketing, eine Nachricht, 32.957 Zeichen) · [Zur Quelle](https://brand.pulumi.com/mcp-server/)

**Geprüft am:** 17. September 2026

**Einstufung:** Messung · eigene, reproduzierbar · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#pulumi-brand-mcp

---

## statista-mcp

**Aussage:** Statista betreibt einen MCP-Server unter api.statista.ai/v1/mcp, dokumentiert sind acht Werkzeuge, eines als veraltet. Abgerechnet wird in Credits, gestaffelt nach Antwortart: Suchen kostet 0 oder 1 Credit, das Abrufen der Zahlen selbst 10 bis 15, bei zwei Abrufwerkzeugen je Datensatz. Ohne Schlüssel antwortet der Server mit 401 Unauthorized.

**Was die Staffelung nicht sagt:** Was ein Credit in Geld kostet, steht in der gesamten Dokumentation nirgends, die einzige Preisseite nennt Verhältnisse. Belegt ist, was teuer ist, nicht wie teuer. Die Abrufwerkzeuge für Statistiken und Market Insights holen bis zu sechs Datensätze je Aufruf. Die Credit-Tabelle führt noch das veraltete get-chart-data-by-id statt seines Nachfolgers fetch-statistics, die Skill-Seite spricht weiter von sechs Werkzeugen; das neue Werkzeug feedback liefert keine Daten, es nimmt Rückmeldungen zu den Treffern entgegen. Vier der acht Werkzeuge betreffen Market und Consumer Insights, also Marktprognosen und Umfragedaten, nicht den Statistik-Katalog; Daten liefern davon nur zwei, die beiden anderen geben Suchtreffer zurück. **Was der Eintrag nicht belegt:** Herstellerangaben über das eigene Produkt. Unabhängig gemessen ist allein, dass der Endpunkt antwortet und ohne Schlüssel abweist, nichts über Verbreitung oder Nutzung. Die Bestandszahlen der Pressemitteilung vom 20. November 2025 sind nicht verwendet: über eine Million Statistiken meint dort den über MCP zugänglichen Teil, 1,5 Millionen den Gesamtbestand, beides Herstellerangaben ohne Zählvorschrift.

**Quelle:** Statista, Entwicklerdokumentation MCP Server, Credit Logic und Updates, Werkzeuge und Kreditkosten einzeln ausgezählt, am 10. September 2026 sechs, am 13. Dezember 2026 acht · eigene Abfrage des Endpunkts ohne Schlüssel, zuletzt am 13. Dezember 2026 · Pressemitteilung vom 20. November 2025 · abgerufen am 10. September 2026 · [Pressemitteilung](https://www.statista.com/press/p/statista_next_ai_leap/) · [Zur Quelle](https://docs.platform.statista.ai/pricing/credit-logic)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#statista-mcp

---

## veeva-mlr

**Aussage:** Im regulierten Pharma-Freigabeverfahren ist maschinelle Vorprüfung von Markenvorgaben ausgeliefertes Produkt: Veeva meldet am 3. Dezember 2025 einen Quick Check Agent. Für Falcon MLR, den im Juni 2026 übernommenen Anbieter Copli, nennt Veeva das Potenzial, binnen fünf Jahren 70 Prozent oder mehr der MLR-Handarbeit zu beseitigen.

**Was der Eintrag nicht belegt:** eine Wirkung. Die 70 Prozent sind Absicht unter Zukunftsvorbehalt. Alle Angaben stammen vom Anbieter, geprüft ist nur, dass er sie macht. Der Agent prüft gegen hinterlegte Vorgaben und entscheidet nichts; die Freigabe ist hier ein regulatorisch erzwungenes Verfahren, die Übertragung auf andere Marken bleibt Analogie. **Die Werbezahl trägt das nicht:** 57 Prozent kürzere Prüfzyklen bewirbt Veeva heute auf der Produktseite, ohne Stichprobe, Ausgangswert und Rechenvorschrift; wortgleich stehen sie schon in einem Datenblatt vom 2. Mai 2017, dieselbe Zahl in einem vom 21. März 2016, also mindestens neun Jahre vor dem ersten Agenten, in Unterlagen, die KI kein einziges Mal erwähnen. **Im Einzelnen:** Der Quick Check Agent prüft Inhalte anhand redaktioneller, Marken-, Markt-, Kanal- und Compliance-Vorgaben, bevor die MLR-Prüfung selbst beginnt. Am 23. Juni 2026 hat Veeva Copli übernommen und als Falcon MLR gestartet.

**Quelle:** Veeva Systems, Pressemitteilungen zur Verfügbarkeit der Veeva AI Agents und zur Übernahme von Copli, beide im Volltext geprüft · 3. Dezember 2025 und 23. Juni 2026 · die 57 Prozent bewirbt Veeva heute auf der Produktseite Veeva PromoMats Review and Approve, abgerufen 10. September 2026 · Altersnachweis: Veeva-Datenblatt „Ensuring End-to-End Commercial Content Compliance“ (PromoMats for EU), PDF-Erstellungsdatum 2. Mai 2017, veeva.com/eu/wp-content/uploads/2017/05/PromoMats-for-EU-Datasheet.pdf, dieselbe Zahl in der Fassung mit PDF-Erstellungsdatum 21. März 2016, veeva.com/eu/wp-content/uploads/2012/07/PromoMats-for-EU-Datasheet-1.pdf · [Produktseite](https://www.veeva.com/products/veeva-promomats/mlr-review/) · [Zur Quelle](https://www.veeva.com/resources/veeva-ai-agents-now-available-to-increase-productivity-and-customer-centricity/)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Selbstauskunft · Gruppe: Vorläufig: nicht begutachtet, Einzeltest, Prognose, Selbstauskunft, Beta oder meist falsch zitiert

**Direktlink:** https://robert-haase.de/belege.html#veeva-mlr

---

## google-ads-textregeln

**Aussage:** In Google Ads lassen sich Markenregeln in eigenen Worten hinterlegen, in Performance-Max- und in Search-Kampagnen mit AI Max: je Kampagne bis zu 25 ausgeschlossene Begriffe und bis zu 40 Vorgaben, vor allem dazu, was zu vermeiden ist. Beide wirken nur auf automatisch angepasste Textbausteine, nicht auf Bilder.

**Was die Zahl nicht sagt:** Das sind Produktgrenzen, keine Messung. Die Funktion läuft als „experimental beta“, Google nennt selbst mögliche Einschränkungen; Obergrenzen und Verhalten können sich ändern. Google überführt die Funktion in AI Brief: Konten mit aktiven Textvorgaben werden laut Hilfeseite automatisch umgestellt, angepeilt im ersten Halbjahr 2027; dort heißen die Regeln Messaging Guidelines, mit denselben Obergrenzen, und können auch festlegen, was eine Anzeige enthalten soll. Die Regeln hängen an der Kampagne, nicht an der Marke: Wer zehn Kampagnen führt, pflegt zehn Regelsätze, und außerhalb von Google Ads gelten sie nicht; Vorgaben lassen sich aus einer anderen Kampagne kopieren, die Kopie ist danach von der Quelle unabhängig. Ob die erzeugten Texte die Vorgaben einhalten, sagt die Dokumentation nicht; sie beschreibt nur, dass die Vorgaben berücksichtigt werden. **Im Einzelnen:** Die Vorgaben nennen, welche Vorstellungen, Verknüpfungen oder Stile zu vermeiden sind; laut Hilfeseite können sie auch den Ton festlegen, an den sich die Texte halten sollen. Auf der Hilfeseite warnt Google, ungeeignete Vorgaben könnten eine große Zahl brauchbarer Texte entfernen und die Leistung senken.

**Quelle:** Google-Ads-Hilfe, „Use text guidelines with Performance Max and Search campaigns (beta)“, abgerufen am 17. September und 13. Dezember 2026 · Google-Ads-Hilfe zu AI Brief, abgerufen am 13. Dezember 2026 · erweiterter Beta-Zugang für alle Werbetreibenden weltweit laut Google-Blog vom 26. Februar 2026 · [Zur Quelle](https://support.google.com/google-ads/answer/16489313)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#google-ads-textregeln

---

## microsoft-brand-kit

**Aussage:** Ein Brand Kit in Microsofts Copilot bündelt Vorlagen, Bilder, Logos, Farben, Schriften und eine beschriebene Markenstimme. Offiziell wird es erst, wenn ein Brand Manager es übernimmt; danach ändern es nur noch Brand Manager. Ein förmliches Freigabeverfahren gibt es laut Microsoft nicht, die Prüfung vereinbaren Ersteller und Brand Manager selbst.

**Was der Eintrag nicht belegt:** Es sind Angaben des Herstellers über das eigene Produkt, nirgends unabhängig geprüft. Belegt ist, was die Dokumentation beschreibt, nicht wie verlässlich Copilot die Vorgaben anwendet. **Geändert im Oktober 2026:** Bis September beschrieb Microsoft auf einer eigenen Seite, wie Copilot eine Marke aus genau einem PDF mit Richtlinien lernt, das vorhandene Werte im Kit überschreibt, die Markenstimme eingeschlossen. Diese Seite leitet seit Oktober dauerhaft auf die Brand-Kit-Seite um, und dort ist kein Import von Richtlinien mehr beschrieben. Ob die Funktion entfallen ist oder nur nicht mehr dokumentiert, sagt Microsoft nicht. **Was daraus folgt:** Wer freigibt, regelt die Software nicht; das bleibt eine Absprache in der Organisation. Große Bildbestände gehören laut Microsoft nicht ins Kit, die Mediendatenbank (DAM) bleibt die maßgebliche Quelle, ihre Anbindung ist erst angekündigt. **Bedingungen:** Die Funktion verlangt eine Lizenz für Microsoft Copilot Premium und wirkt in Copilot für PowerPoint und Excel. Neben offiziellen Kits gibt es persönliche, die ausdrücklich keine Freigabe der Organisation darstellen.

**Quelle:** Microsoft, Support-Seite „Create and manage official Brand kits in the Microsoft Copilot app“, laut Seite zuletzt aktualisiert im Oktober 2026, Abschnitte „Make a Brand Kit official“ und „Frequently asked questions“ · abgerufen am 1. November 2026 · frühere Seite „Use guidelines to manage brand kits in the Microsoft Copilot app“ mit dem Import aus einem PDF, abgerufen am 17. September 2026, seit Oktober 2026 umgeleitet ([Archivfassung vom 16. September 2026](https://web.archive.org/web/20260916022323/https://support.microsoft.com/en-us/microsoft-365-copilot/use-guidelines-to-manage-brand-kits-in-the-microsoft-365-copilot-app)) · [Zur Quelle](https://support.microsoft.com/en-us/microsoft-365-copilot/create-and-manage-official-brand-kits-in-the-microsoft-365-copilot-app)

**Geprüft am:** 1. November 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#microsoft-brand-kit

---

## muse-connectors

**Aussage:** Meta hat seinen persönlichen Agenten Muse am 8. September 2026 in den USA gestartet, inzwischen auch in Kanada. Unternehmen können eigene Connectors einreichen, die Meta auf Funktion, Sicherheit und Recht prüft, bevor Nutzer sie in Muse finden; seit dem 29. September gibt es eine Fassung für kleine Unternehmen und selbst gebaute Connectors.

**Was der Eintrag nicht belegt:** Verbreitung, Nutzung oder Umsatz. Es sind Angaben des Anbieters zum eigenen Produkt am Starttag. **Die Technik bleibt offen:** Welches Protokoll hinter den Connectors steht, nennen beide Seiten nicht, MCP kommt dort nicht vor. **Die Reichweite auch:** Muse gibt es in den USA und Kanada für Erwachsene, und wie viele Unternehmen einen Connector eingereicht haben, steht nirgends. Die Fassung für kleine Unternehmen nennt 15 Connectors, darunter Canva, Figma, Notion, Shopify und Slack, und verspricht, ohne Freigabe nichts zu veröffentlichen, zu senden oder auszugeben. **Im Einzelnen:** Die Nutzer entscheiden, mit welchen Anwendungen Muse sich verbindet und wie viel Zugriff er bekommt, und vor sensiblen Schritten wie dem Versand einer E-Mail oder einem Kauf fragt er nach.

**Quelle:** Meta, Newsroom „Introducing Muse“, 8. September 2026, für Start, Zugriffsentscheidung und Rückfrage vor sensiblen Schritten; Einreichung, Prüfung auf Funktion, Sicherheit und Recht sowie das Verzeichnis auf der Plattformseite · beide abgerufen am 19. September 2026 · Meta, „The Future Is for Everyone: Muse for Small Business“, 29. September 2026, aktualisiert am 8. Oktober 2026 ([zur Fassung für kleine Unternehmen](https://about.fb.com/news/2026/09/introducing-muse-small-business/)), abgerufen am 1. November 2026 · [Muse-Plattformseite](https://muse.ai/platform) · [Zur Quelle](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)

**Geprüft am:** 1. November 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#muse-connectors

---

## olivares-access-map

**Aussage:** Für die Rechte von KI-Agenten gibt es Software: Olivares findet Agenten, MCP-Server und Werkzeuge im eigenen Betrieb, führt eine Karte der Lese- und Schreibrechte und stellt ihr gegenüber, was tatsächlich beobachtet wurde. Regeln werden an vier Stellen deny-closed durchgesetzt, darunter ein Gate für MCP-Werkzeugaufrufe.

**Was der Eintrag nicht belegt:** Wirkung, Verbreitung oder Nutzung. Die Beschreibung stammt aus dem Repository des Anbieters, das inzwischen als Olivares AI auftritt, am 12. November 2026 mit dem Status „beta“ und 0.9 als nächster Version, ohne Kundenzahlen. **Der Gegenstand ist ein anderer:** Geprüft werden Zugriffe, Werkzeuge und Ausgaben. Ob eine Aussage im Namen einer Marke gemacht werden darf, entscheidet dieses Werkzeug nicht. **Im Einzelnen:** Olivares findet außerdem Sitzungen, Modelle und Identitäten. Budgets können Ausgaben sperren oder drosseln, und jede Entscheidung landet in einem signierten, manipulationssicheren Protokoll; Hash-Verkettung und Ed25519, die das Repository im September nannte, beschreibt es am 12. November nicht mehr.

**Quelle:** Olivares, Repository olivaresai/olivares, README mit Inventar, Access Map, vier Durchsetzungspunkten, Budgets und signiertem Protokoll; Kern unter AGPL-3.0, SDK und Connectors unter Apache-2.0, selbst gehostet · abgerufen am 20. September und 12. November 2026 · [Zur Quelle](https://github.com/olivaresai/olivares)

**Geprüft am:** 12. November 2026

**Einstufung:** Herstellerdokumentation · Beta · Gruppe: Vorläufig: nicht begutachtet, Einzeltest, Prognose, Selbstauskunft, Beta oder meist falsch zitiert

**Direktlink:** https://robert-haase.de/belege.html#olivares-access-map

---

## adobe-markenpruefung

**Aussage:** Adobe prüft Kampagnenentwürfe maschinell gegen hinterlegte Markenrichtlinien und zeigt das Ergebnis als Prozentwert: den Anteil der geprüften Richtlinien, die ein Entwurf besteht, nach jeder Änderung neu gerechnet.

**Was der Eintrag nicht belegt:** eine Wirkung. Es sind Angaben des Herstellers über das eigene Produkt, nirgends unabhängig geprüft, ohne Stichprobe und ohne Angabe, wie gut die Prüfung trifft. **Was der Prozentwert nicht sagt:** Er zählt Regeln, er gewichtet sie nicht. Eine verfehlte Logoregel wiegt in der Zahl so viel wie eine verfehlte Kommaregel. **Und was er nicht verhindert:** Die Dokumentation beschreibt die Anzeige als Hinweis auf Verbesserungsmöglichkeiten und nennt keine Sperre; die einzelnen Prüfungen lassen sich zudem abschalten. Wer eine Regel entschieden hat und seit wann sie gilt, steht in keiner dieser Antworten. **Im Einzelnen:** Neben dem Prozentwert gibt es Bestanden-oder-nicht-Ergebnisse für Kanalvorgaben wie Meta und LinkedIn und für die Barrierefreiheit nach ADA.

**Quelle:** Adobe, Dokumentation „Brand Validation in Adobe GenStudio for Performance Marketing“ (Experience League), Abschnitte zur Berechnung des Werts, zu den drei Prüfarten und zum erneuten Prüfen · abgerufen am 20. September 2026 · [Zur Quelle](https://experienceleague.adobe.com/en/docs/genstudio-for-performance-marketing/user-guide/guidelines/brand-validation)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#adobe-markenpruefung

---

## markup-ai-stilpruefung

**Aussage:** Markup AI prüft Inhalte gegen die eigenen Sprach- und Stilvorgaben und ist selbst über MCP erreichbar: Der Anbieter betreibt einen MCP-Server unter api.markup.ai für Assistenten wie Claude oder Cursor. Das Werkzeug markiert, was nicht passt, begründet es und liefert einen Formulierungsvorschlag zum Übernehmen.

**Was der Eintrag nicht belegt:** Wirkung, Verbreitung oder Trefferquote. Die Beschreibung stammt vom Anbieter, die Skala der Bewertung nennt die Übersichtsseite nicht. **Der Anschluss ist nicht offen:** Der MCP-Server verlangt eine Anmeldung, per Schlüssel oder OAuth, anders als der öffentliche Marken-Server von Pulumi. **Und der Gegenstand ist ein anderer:** Geprüft wird gegen ein Stilhandbuch. Das Werkzeug markiert und schlägt vor, es gibt nichts frei, und wer eine Regel entschieden hat, steht in seinen Antworten nicht. Das Unternehmen ist nach eigener Angabe aus der Forschung und Technik des Textprüfers Acrolinx hervorgegangen. **Im Einzelnen:** Jeder Text wird zusätzlich gegen die hinterlegten Vorgaben bewertet. Ein Beispiel ist die Aufforderung, einen Absatz auf Abweichungen von der Markenstimme zu prüfen.

**Quelle:** Markup AI, eigene Seite und Dokumentation: Prüfung von Inhalten gegen Markenstimme und Stilvorgaben mit Markierung, Begründung und Vorschlag, Bewertung gegen die hinterlegten Vorgaben, Herkunft aus Acrolinx · Anschluss und Anmeldung aus der Anleitung zum MCP-Server ([Anleitung zum MCP-Server](https://docs.markup.ai/mcp/vscode-mcp)) · abgerufen am 20. September 2026 · [Zur Quelle](https://markup.ai/)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#markup-ai-stilpruefung

---

## agentenstandards-verbreitung

**Aussage:** Websites, die sich KI-Agenten maschinenlesbar erklären, sind bisher die Ausnahme. Cloudflare prüft die 200.000 meistbesuchten Domains: Von 117.018 erfolgreich geprüften führen am 9. November 2026 0,64 Prozent eine MCP Server Card, 0,64 Prozent Agent Skills und 9,3 Prozent Content Signals; Werkzeuge für Agenten per WebMCP bieten 1,4 Prozent an.

**Was die Zahl nicht sagt:** Gezählt werden Dateien und Endpunkte, die ein Scan an festen Adressen findet, etwa /.well-known/mcp/server-card.json, nicht ihre Nutzung; ob ein Agent sie liest, misst Radar nicht. Es ist eine Messung des Anbieters mit eigener Auswahl: Suchmaschinen sowie leere und nicht erreichbare Infrastruktur sind ausgenommen, und nicht jeder Standard passt zu jeder Website, x402 etwa nur zu Bezahlinhalten, WebMCP nur zu Seiten, die Agenten Werkzeuge anbieten. **Die WebMCP-Zahl ist die unsicherste:** Am 21. September 2026 führte Radar dafür noch keinen Wert, danach schwankte die Zahl von Woche zu Woche zwischen 1.501 und 4.761 Domains (28. September 4.338, 5. Oktober 4.761, 12. Oktober 2.853, 19. Oktober 3.995, 26. Oktober 1.501, 9. November 1.636). Wie Radar WebMCP erkennt und ob sich die Erkennung geändert hat, beschreibt Cloudflare nicht; Werkzeuge, die eine Seite erst per JavaScript anmeldet, kann ein Scan übersehen. Auch andere Werte springen zwischen den Ständen, UCP etwa von 4,8 über 3,4 auf 4,7 Prozent, Content Signals binnen zwei Wochen von 2,4 auf 5,3 Prozent und bis zum 9. November auf 9,3 Prozent. Die Datenschnittstelle nennt am 9. November 161.022 Domains insgesamt, die Seite spricht weiter von den 200.000 meistbesuchten. **Im Kleinen gemessen:** Die eigenen Erhebungen zur robots.txt deutschsprachiger Medien und der Unternehmen aus DAX, MDAX und SDAX und der Eintrag zu Content-Signal zählen dieselbe Frage an bekannten Listen. Wie viele Händler UCP betreiben, nennen die beteiligten Firmen selbst nicht, wie der Eintrag zum UCP-Gremium belegt; Radar ist eine zweite Zählung von außen. **Im Einzelnen:** Eine MCP Server Card beschreibt einen eigenen MCP-Server. Unter den Handelsprotokollen kommt UCP auf 4,4 Prozent, AP2 auf vier Domains. Einen Agentenkatalog nach ARD weist Radar seit November aus, bei 0,31 Prozent.

**Quelle:** Cloudflare Radar, Seite „AI Insights“, Abschnitt „Adoption of AI agent standards“, Stand 9. November 2026 · 117.018 erfolgreich geprüfte unter den 200.000 meistbesuchten Domains, Werte über die Datenschnittstelle der Seite abgefragt · Methode und Prüfpfade im Blogbeitrag „Introducing the Agent Readiness score“ vom 17. April 2026 ([zum Methodenbeitrag](https://blog.cloudflare.com/agent-readiness/)) · frühere Stände 21. September 2026 mit 107.155, 12. Oktober 2026 mit 109.493 und 26. Oktober 2026 mit 114.605 Domains, Wochenwerte über den Parameter dateEnd · abgerufen am 9. November 2026, am 12. November gegengelesen · [Zur Quelle](https://radar.cloudflare.com/ai-insights)

**Geprüft am:** 9. November 2026

**Einstufung:** Messung · Anbieter · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#agentenstandards-verbreitung

---

## markenstimme-als-skill

**Aussage:** Auch Google legt Markenregeln als verwaltete Anweisung für seinen Assistenten ab: In Google Workspace sollen sogenannte Skills, am 17. September 2026 als Beta vorgestellt und seit November für Business- und Enterprise-Editionen eingeführt, unter anderem „approved tone, voice, and visual identity across email drafts and files“ sichern.

**Was der Eintrag nicht belegt:** Nutzung. Es ist Herstellerdokumentation ohne Zahlen. In Workspace standen Skills zunächst nur Organisationen offen, deren Administrator die Gemini-Beta eingeschaltet hat. Am 30. September 2026 kündigte Google die allgemeine Einführung an, ab 5. Oktober für Organisationen, die Neuerungen früh erhalten, ab 19. Oktober für die übrigen; am 13. Oktober meldete Google sie für die Workspace-Apps und Workspace Studio als verzögert „until further notice“. Am 10. November 2026 nahm Google sie wieder auf: Skills in Workspace kommen seit 9. November für Organisationen, die Neuerungen früh erhalten, ab 30. November für die übrigen, jeweils in bis zu 15 Tagen, für Business- und Enterprise-Editionen und standardmäßig eingeschaltet. Einen Beta-Hinweis tragen dieser Beitrag und die Hilfeseite nicht mehr (erneut gelesen am 5. Dezember 2026); die Einführung für die übrigen Organisationen war laut Zeitplan bis Mitte Dezember 2026 vorgesehen, eine Meldung über den Abschluss gab es bis 22. Dezember nicht. Zur Verfügbarkeit in der EU sagen beide Beiträge nichts. Laut dem Beitrag vom 10. November verstehen Skills in Workspace derzeit nur englische Prompts und Anweisungen („currently support English prompts and instructions only“). In Gemini Enterprise dürfen die Editionen Standard, Plus und Pay-as-you-go Skills anlegen, Frontline nicht. **Einordnung:** Nach Microsofts Brand Kits und Adobes Markenprüfung legt damit ein dritter großer Anbieter Markenregeln als Konfiguration seines Assistenten ab, wie die Einträge zu beiden zeigen. **Auch im Browser:** Seit 10. Dezember 2026 nehmen Skills in Gemini in Chrome Referenzdateien auf, laut Google etwa Checklisten, Stilleitfäden und Schreibproben, und lassen sich als SKILL.md im- und exportieren; als Beispiel nennt Google Entwürfe, die nach den eigenen Schreibproben klingen sollen. Das gilt nur für Chrome auf dem Desktop, Zahlen nennt Google nicht. **Gems gehen in Skills auf:** Laut Hilfeseite ersetzen Skills die Gems 2027. Seit 17. November 2026 liegen Gems in den Einstellungen der Gemini-App und bleiben nutzbar; frühestens ab 1. März 2027 lassen sie sich in Business- und Enterprise-Editionen nicht mehr nutzen, verbliebene Gems werden automatisch zu Skill-Entwürfen. Markenregeln, die heute als Gem abgelegt sind, ziehen damit um. **Im Einzelnen:** Administratoren können geprüfte Skills der Organisation kuratieren und verteilen. In Gemini Enterprise nennt die Dokumentation das Schreiben „in your brand voice“ als Beispiel: Jede Skill ist eine Datei SKILL.md nach einem offenen Standard, und verlangt der Administrator eine Freigabe, erreicht eine geteilte Skill andere erst danach.

**Quelle:** Google Workspace Blog, Ali Douvre, „Teach Gemini your team’s know-hows with skills in Google Workspace“, 17. September 2026 · Google Cloud, „Create and manage skills | Gemini Enterprise“, zuletzt aktualisiert am 24. September 2026 · beide abgerufen am 28. September 2026 · Google Workspace Updates, „Introducing skills in the Gemini app and Workspace, plus what’s next for Gems“, 30. September 2026, mit Nachtrag vom 13. Oktober 2026 ([zur Ankündigung](https://workspaceupdates.googleblog.com/2026/09/skills-gemini-app-workspace.html)) · Google Workspace Help, „About the transition from Gems to skills“ ([zur Hilfeseite](https://knowledge.workspace.google.com/admin/generative-ai/gemini-app/about-the-transition-to-skills)) · beide abgerufen am 16. Oktober 2026 · Google Workspace Updates, „An update on the launch of skills in the Gemini app and Workspace“, 13. Oktober 2026 ([zum Stand der Einführung](https://workspaceupdates.googleblog.com/2026/10/an-update-on-launch-of-skills-in-gemini-app-and-workspace.html)), abgerufen am 1. November 2026 · [Dokumentation zu Gemini Enterprise](https://docs.cloud.google.com/gemini/enterprise/docs/skills) · Google Workspace Updates, „Scale customized AI across your team with skills in Google Workspace and Workspace Studio“, 10. November 2026, gelesen am 12. November 2026 ([zur Einführung](https://workspaceupdates.googleblog.com/2026/11/skills-in-workspace.html)) · Google, Hafsah Ismail, „Get more done in Chrome with 3 updates to skills“, 10. Dezember 2026, und Chrome for Developers, „Build and import agent skills in Gemini in Chrome“, 17. November 2026, beide gelesen am 13. Dezember 2026 ([zu den Skills in Chrome](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)) · Archiv der Google Workspace Updates für Dezember 2026, durchgesehen am 22. Dezember 2026 · [Zur Quelle](https://workspace.google.com/blog/product-announcements/teach-gemini-your-teams-know-hows-with-skills-in-google-workspace)

**Geprüft am:** 22. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#markenstimme-als-skill

---

## staat-als-einzige-quelle

**Aussage:** Seit dem 29. September 2026 beantwortet america.gov Fragen an die US-Regierung in einem Eingabefeld, laut Betreiber aus rund 29.000 Regierungswebsites, mit Link auf die Quelle.

**Was der Eintrag nicht belegt:** dass die Antworten richtig sind. Eine systematische Prüfung gibt es nicht, nur Stichproben von Journalisten: CBS News stellte 37 Gesundheitsfragen; Notfälle beantwortete der Dienst richtig, andere Antworten waren veraltet oder erwähnten eine gerichtliche Anordnung nicht, und die Behördenseiten widersprechen sich teils selbst. Die 29.000 Websites und die sofortige Aktualisierung sind Angaben zum Start. Dahinter laufen laut Gebbia Modelle von Google (Gemini) und xAI (Grok); Fragen zu Datenschutz und Verträgen hat das Weiße Haus nicht beantwortet. **Der Betreiber über sich:** „The accuracy of our answers is never influenced by third parties.“ In den FAQ rät er zugleich, vor wichtigen Entscheidungen die Quellen zu jeder Antwort zu prüfen. **Die Rechtsgrundlage:** Die Executive Order 14432 vom 29. September 2026 macht America.gov zum „single point of entry“ für Bundesdienste mit mehr als 100.000 Nutzern in zwölf Monaten; die eingesetzte Technik soll „accurate, reliable, and transparent“ sein, Vorgaben zu Quellenangaben enthält die Verordnung nicht. **Im Einzelnen:** Änderungen auf Behördenseiten sollen laut dem Chief Design Officer der Regierung, Joe Gebbia, sofort in die Antworten einfließen.

**Quelle:** America.gov, „How it works“ · Angaben zum Start laut FedScoop (Madison Alder) und Nextgov/FCW (Christian Robles), beide 29. September 2026 · die 29.000 Websites gibt FedScoop als Angabe von America.gov wieder, auf „How it works“ standen sie am 1. Oktober 2026 nicht, in den FAQ steht die Zahl am 16. Oktober 2026, ohne Herleitung · CBS News, Céline Gounder, 30. September 2026 · alle abgerufen am 30. September 2026 · Executive Order 14432, „Streamlining Access to Government Services Through America.gov“, 29. September 2026 ([zur Verordnung](https://www.whitehouse.gov/presidential-actions/2026/09/streamlining-access-to-government-services-through-america-gov/)) · America.gov, FAQ ([zu den FAQ](https://america.gov/faq)) · beide abgerufen am 16. Oktober 2026 · [FedScoop](https://fedscoop.com/trump-launches-ai-site-america-gov/) · [CBS News](https://www.cbsnews.com/news/america-gov-chatbot-health-questions/) · [Zur Quelle](https://america.gov/how-it-works)

**Geprüft am:** 16. Oktober 2026

**Einstufung:** Fallbeispiel · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#staat-als-einzige-quelle

---

## chatgpt-plugin-pruefung

**Aussage:** Wer ein Plugin mit MCP-Verbindung ins ChatGPT-Verzeichnis bringen will, muss festlegen, was es nicht tun soll: Für die erste Prüfung verlangt OpenAI genau fünf positive und drei negative Testfälle. Nach der Veröffentlichung prüft OpenAI den MCP-Server täglich, neue Werkzeuge bleiben bis zur Freigabe gesperrt.

**Was der Eintrag nicht belegt:** Nutzung oder Wirkung. Die Seite nennt keine Zahlen zu Plugins, Prüfdauer oder Ablehnungen und trägt kein Datum; Plugins gehörten zu den Neuheiten von OpenAIs DevDay am 29. September 2026. Geprüft werden Funktion und Richtlinien, nicht ob die Aussagen einer Marke stimmen: Die negativen Testfälle schreibt der Anbieter des Plugins selbst. **Im Einzelnen:** Ein negativer Testfall beschreibt eine Anfrage, bei der das Plugin nicht handeln soll, warum nicht, und welche Ablehnung, Rückfrage oder sichere Ausweichlösung erwartet wird. Markenfarbe und Logo, jeweils auch in einer dunklen Variante, sind eigene Felder im Manifest.

**Quelle:** OpenAI Developers, „Submission“, Einreichung von Plugins für das ChatGPT-Verzeichnis, mit Beispiel-Manifest, ohne Datum, abgerufen am 30. September 2026 · Plugins als Neuheit: OpenAI, „DevDay 2026 Recap“, 29. September 2026 · [DevDay 2026 Recap](https://openai.com/index/devday-2026-recap/) · [Zur Quelle](https://developers.openai.com/plugins/deploy/submission)

**Geprüft am:** 13. Dezember 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#chatgpt-plugin-pruefung

---

## mcp-server-cards

**Aussage:** Für das Model Context Protocol ist eine Erweiterung abgeschlossen, mit der ein Agent einen entfernten MCP-Server vor dem Verbinden erkennt: Eine Server Card beschreibt Identität, Adressen und Protokollversionen. Werkzeuge, Ressourcen und Prompts lässt sie bewusst weg.

**Was der Eintrag nicht belegt:** Verbreitung und Nutzung. Die Erweiterung ist optional; laut Cloudflare führten am 12. Oktober 2026 0,51 Prozent der geprüften Domains eine Server Card, wie der Eintrag zur Verbreitung der Agenten-Standards zeigt. **Wo sie liegt, ist nicht einheitlich:** Die Erweiterung empfiehlt die Adresse des Servers mit dem Zusatz /server-card und erlaubt einer Website, ihre Karten in einem Katalog unter /.well-known/ai-catalog.json aufzulisten. Cloudflares Zählung sucht unter /.well-known/mcp/server-card.json, und Googles Prüfwerkzeug Lighthouse prüft ein drittes Format, Agentic Resource Discovery. Dessen Version 1.0 vom 17. Dezember 2026 behandelt /.well-known/ard.json und /.well-known/ai-catalog.json gleich; die zweite Adresse nennt auch die Erweiterung. Lighthouse hatte seit Version 13.6.0 vor ai-catalog.json gewarnt, seit Version 13.9.0 vom 17. Dezember 2026 nicht mehr. **Was daraus für Marken folgt:** Eine Server Card sagt einem Agenten, dass es einen Markenserver gibt und wo; was die Marke darüber erlaubt, steht nicht darin.

**Quelle:** Model Context Protocol, SEP-2127 „MCP Server Cards“, Extensions Track, Status Final, angelegt am 21. Januar 2026, letzte inhaltliche Überarbeitung im Pull Request 3242 vom 20. August 2026 · abgerufen am 15. Oktober 2026 · Lighthouse: Pull Requests 17258 und 17259 zur Umstellung auf Agentic Resource Discovery v0.91, zusammengeführt am 9. Oktober 2026, ausgeliefert mit Release 13.6.0 vom 27. Oktober 2026, abgerufen am 13. Dezember 2026 ([zum Pull Request](https://github.com/GoogleChrome/lighthouse/pull/17259)) · Lighthouse-Release 13.9.0 vom 17. Dezember 2026 ([zu Release 13.9.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.0)) und Agentic Resource Discovery, Version 1.0 vom 17. Dezember 2026 ([zur Spezifikation](https://agenticresourcediscovery.org/spec/)), beide gelesen am 22. Dezember 2026 · [Zur Quelle](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2127-mcp-server-cards.md)

**Geprüft am:** 22. Dezember 2026

**Einstufung:** Normung · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#mcp-server-cards

---

## chatgpt-anzeigen-umschreiben

**Aussage:** Seit dem 30. Oktober 2026 schreibt ChatGPT Anzeigen von Werbetreibenden automatisch um: neue Überschriften und Beschreibungen, Übersetzungen, angepasste Bilder und eine andere Zielseite auf der eigenen Website. Die Varianten laufen laut OpenAI ohne Prüfung oder Freigabe jeder Fassung und ohne Vorschau; wer das nicht will, muss es abschalten.

**Was der Eintrag nicht belegt:** wie oft und wie stark umgeschrieben wird und wie viele Werbetreibende abgeschaltet haben. Es ist Herstellerdokumentation ohne Zahlen, Länder nennt die Seite nicht. **Was daraus folgt:** Die Voreinstellung liegt beim Kanal, nicht bei der Marke. Was eine Marke im Anzeigentext sagt, setzt ChatGPT je Gespräch neu zusammen, aus der vorhandenen Anzeige, der Zielseite und dem Gesprächskontext. Anders als Google für seine automatisch angepassten Texte nennt OpenAI keine Markenvorgaben und keine ausgeschlossenen Begriffe, nur den Schalter und den Rat, Anzeigen und Zielseiten aktuell zu halten; wie Google das regelt, zeigt der Eintrag zu den Textregeln in Google Ads, dasselbe Muster der Voreinstellung der Eintrag zu Shopifys Agentenkanälen. **Im Einzelnen:** Abgeschaltet wird im Ads Manager unter „Manage settings“, für das Konto oder je Kampagne; bestehende Abwahlen bleiben erhalten, die Einstellung der Kampagne geht vor. Die Anzeigen ändern laut OpenAI die Antworten von ChatGPT nicht.

**Quelle:** OpenAI Help Center, „Creative enhancements for ChatGPT Ads“, Abschnitte „What can change“, „Manage creative enhancements“ und „Frequently asked questions“, aktualisiert Ende Oktober 2026 · abgerufen am 1. November 2026 · [Zur Quelle](https://help.openai.com/en/articles/20001614-creative-enhancements-for-chatgpt-ads)

**Geprüft am:** 1. November 2026

**Einstufung:** Herstellerdokumentation · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#chatgpt-anzeigen-umschreiben

---

## open-source-aufgegeben

**Aussage:** In einer Studie von Forschenden um Guilherme Avelino aus dem Jahr 2019 waren von 1.932 populären GitHub-Projekten 315 aufgegeben, 16 Prozent: Keiner der Kernentwickler hatte seit mindestens einem Jahr etwas beigetragen. 128 davon, 41 Prozent, überlebten, weil neue Kernentwickler die Pflege übernahmen.

**Was die Zahlen nicht sagen:** wie es um Repositories allgemein steht. Ausgewählt wurden je die 500 meistbesternten Projekte in sechs Sprachen (JavaScript, Python, Ruby, C/C++, Java, PHP), gefiltert von 3.000 auf 1.932: ohne Projekte mit lückenhafter Geschichte, unter zwei Jahren Entwicklung oder ohne Software. Es sind große, beliebte Projekte, und der Stand ist von 2019. Kernentwickler sind die kleinste Gruppe, die zusammen mindestens die Hälfte der Dateien verantwortet; die Schwelle von einem Jahr haben die Autoren unter fünf getesteten als die am wenigsten fehleranfällige gewählt. **Was daraus folgt:** Auch beliebte öffentliche Repositories verlieren ihre Pflege, und ein Teil wird nur gerettet, weil jemand anderes übernimmt. Wer ein Repository öffentlich führt, braucht eine benannte Zuständigkeit. **Im Einzelnen:** In einer Befragung von 33 Entwicklern, die übernommen hatten, war die eigene Nutzung das wichtigste Motiv; Zeitmangel und fehlende Schreibrechte waren die größten Hürden.

**Quelle:** Guilherme Avelino, Eleni Constantinou, Marco Tulio Valente und Alexander Serebrenik, „On the abandonment and survival of open source projects: An empirical investigation“, ESEM 2019, IEEE, arXiv 1906.08058 vom 19. Juni 2019 · abgerufen am 1. November 2026 · [Zur Quelle](https://arxiv.org/abs/1906.08058)

**Geprüft am:** 1. November 2026

**Einstufung:** Messung · begutachtet · Gruppe: Begutachtete Studie, unabhängiges Institut, amtliche Statistik, Gericht oder Herstellerdokumentation

**Direktlink:** https://robert-haase.de/belege.html#open-source-aufgegeben

---

## agenten-skill-zitieren

**Aussage:** Nach eigener Messung von robert-haase.de fand ein Agent ohne Hilfe bei acht Fragen zur Sammlung den passenden Eintrag nur in 15 von 24 Läufen; dreimal fehlte die Zahl, obwohl der Eintrag existiert. Agentenkatalog und Skill dieser Seite rief er in keinem Lauf von selbst ab. Mit installiertem Skill traf er 24 von 24, nach zwei statt 4,5 Abrufen.

**Was die Zahlen nicht sagen:** wie Agenten allgemein abschneiden. Getestet ist ein Agent, Claude Sonnet 5.5 in Claude Code, nur mit Seitenabruf und ohne Websuche, auf meiner eigenen Seite, mit meinen Fragen und meiner Bewertung. Die drei Läufe ohne Zahl kamen jedes Mal nach dem Abruf der vollen Belege-Seite, die das Werkzeug kürzt; Werkzeuge, die lange Seiten nicht kürzen, schneiden womöglich besser ab. Die übrigen sechs Fehlgriffe nannten eine andere Zahl, die die Sammlung ebenfalls führt. Dass der Agent mit Skill trifft, ist erwartbar: Der Skill nennt ihm die Textdateien und das Zitierformat. Gemessen ist, dass er sich daran hält, nicht dass er den Skill findet. Die Datei llms.txt lasen ohne Skill 3 von 24 Läufen. Bewertet wurde nach vorher festgelegten Mustern und von Hand nachgelesen.

**Quelle:** Eigene Messung, 2. November 2026 · Claude Sonnet 5.5 in Claude Code 2.1.220, nur Seitenabruf · acht Fragen auf Englisch, je drei Läufe mit und ohne den Skill cite-evidence, 48 Läufe · bewertet je Antwort: Zahl, Grenze, Primärquelle, Einstufung, Permalink · Aufbau, Fragen, Muster und alle Ergebnisse in der Messdatei (englisch) · [Zur Quelle](https://robert-haase.de/messungen/agenten-skill-2026-11-02.md)

**Geprüft am:** 2. November 2026

**Einstufung:** Experiment · eigenes, reproduzierbar · Gruppe: Offene Methode, nicht unabhängig geprüft: Messungen von Anbietern und eigene, Befragungen, Fälle, Recht, Normung

**Direktlink:** https://robert-haase.de/belege.html#agenten-skill-zitieren

---

## webmcp-angeboten-kaum-abgefragt

**Aussage:** Nach Angaben aus dem Chrome-Team werden Werkzeuge für KI-Agenten per WebMCP in Chrome auf rund 0,51 Prozent aller Seitenaufrufe angemeldet; abgefragt werden sie laut einem öffentlichen Chrome-Zähler auf 0,01 Prozent. Ausgeführt werden sie nach Angabe des WebMCP-Teams um Größenordnungen seltener als angemeldet.

**Was die Zahlen nicht sagen:** Beide stehen in einem Antrag des WebMCP-Teams auf eine Ausnahme vom Nutzungslimit des Testbetriebs und einer Antwort darauf in der öffentlichen Liste blink-dev, eine veröffentlichte Statistik ist das nicht. Gezählt wird verschieden: einmal Seiten, die Werkzeuge über ein Testtoken anmelden, einmal Abfragen der Werkzeugliste, auch solche ohne Ergebnis. Es ist ein Testbetrieb mit angemeldeten Partnern; WebMCP ist nicht ausgeliefert. Die Testphase läuft bis Chrome 162, laut Zeitplan stabil am 2. Februar 2027. Am 11. Dezember 2026 hat das Team beantragt, sie bis Chrome 166 zu verlängern, stabil am 30. März 2027: Die Schnittstelle ändert sich nach einer Zusammenarbeit mit Mozilla, und die neue Fassung ist laut Antrag noch vor Chrome 166 geplant. Ein API Owner hat am 16. Dezember zugestimmt. Die Anmeldungen der Partner standen laut Antrag vom Oktober seit Monaten auf einem Plateau. Die 0,01 Prozent sind der Stand vom 2. November 2026 (Zähler: 0,012 Prozent); Mitte Dezember steht der Zähler bei rund 0,02 Prozent. **Im Einzelnen:** Die Ausnahme bis 2,0 Prozent haben drei API Owners zwischen dem 28. Oktober und dem 4. November 2026 freigegeben. Wie viele Websites WebMCP anbieten, zählt der Eintrag zur Verbreitung von Agentenstandards.

**Quelle:** Chromium, Liste blink-dev, Thread „Intent to Extend Experiment: WebMCP“: Antrag des Chrome-WebMCP-Teams vom 28. Oktober 2026, Antwort von Rick Byers vom 2. November 2026, Freigaben am 28. Oktober, 2. und 4. November 2026 · Zähler ModelContextGetTools auf Chrome Platform Status ([zum Zähler](https://chromestatus.com/metrics/feature/timeline/popularity/5904)) · gelesen am 12. November 2026 · zweiter Antrag auf Verlängerung vom 11. Dezember 2026 und Zustimmung von Mike Taylor vom 16. Dezember 2026, gelesen am 22. Dezember 2026 ([zum zweiten Antrag](https://groups.google.com/a/chromium.org/g/blink-dev/c/OMJgebyjV8E/m/UmAmFdVpAgAJ)), Zähler am selben Tag erneut gelesen · [Zur Quelle](https://groups.google.com/a/chromium.org/g/blink-dev/c/lkdLdy5VPoA/m/w-_Sgf06CQAJ)

**Geprüft am:** 22. Dezember 2026

**Einstufung:** Selbstauskunft · Beta · Gruppe: Vorläufig: nicht begutachtet, Einzeltest, Prognose, Selbstauskunft, Beta oder meist falsch zitiert

**Direktlink:** https://robert-haase.de/belege.html#webmcp-angeboten-kaum-abgefragt

---

Ende der Datei: 26 von 26 Einträgen zum Thema Schnittstellen. Letzter Eintrag: webmcp-angeboten-kaum-abgefragt.
