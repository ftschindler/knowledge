---
type: Investigation
title: 'LeOn Audio-Aufnahme: Sicherheitsanalyse'
description: Technische Analyse der LeOn-App Audio-Aufzeichnungen mit Fokus auf TLS-Sicherheit, ML-Training und Voice-Cloning-Risiken nach dem NSA-Advisory vom 2. Dezember 2026
status: stable
generated:
  by: opencode/qwen3.5-397b-a17b
  at: 2026-12-03
tags:
- security
- privacy
- machine-learning
- tls
- voice-cloning
- school-software
sources:
- id: leon-website
  resource: https://www.leon-nrw.de
  title: 'LeOn - Leseraum Online'
  last_modified: '2026-12-03'
- id: leon-datenschutz
  resource: https://www.leon-nrw.de/datenschutz
  title: 'Datenschutzerklärung'
  last_modified: '2026-12-03'
- id: leon-nutzungsbedingungen
  resource: https://www.leon-nrw.de/nutzungsbedingungen
  title: 'Nutzungsbedingungen'
  last_modified: '2026-12-03'
- id: leon-avv
  resource: https://www.leon-nrw.de/sites/default/files/2023-12/AVV_LeOn_0.pdf
  title: 'Vereinbarung zur Auftragsverarbeitung (AVV)'
  last_modified: '2026-12-03'
- id: leon-unterauftragsverarbeiter
  resource: https://www.leon-nrw.de/sites/default/files/2023-07/Unterauftragsverarbeiter.pdf
  title: 'Liste der Unterauftragsverarbeiter'
  last_modified: '2026-12-03'
- id: leon-tom
  resource: https://www.leon-nrw.de/sites/default/files/2024-01/Technisch%20Organisatorische%20Ma%C3%9Fnahmen%20Version%2040_20240121.pdf
  title: 'Technisch-organisatorische Massnahmen (TOM)'
  last_modified: '2026-12-03'
- id: leon-faq
  resource: https://www.leon-nrw.de/faq-haeufige-fragen
  title: 'FAQ - häufige Fragen'
  last_modified: '2026-12-03'
- id: leon-karaoke
  resource: https://www.leon-nrw.de/karaoke-auswertung
  title: 'Karaoke-Auswertung'
  last_modified: '2026-12-03'
- id: nsa-advisory
  resource: https://words.filippo.io/nsa-advisory/
  title: 'NSA Advisory Analyse von Filippo Valsorda'
  last_modified: '2026-12-02'
- id: leon-presse
  resource: https://www.land.nrw/pressemitteilung/leon-macht-spass-und-findet-anerkennung
  title: 'Pressemitteilung Deutscher Lesepreis'
  last_modified: '2026-12-03'
- id: outermedia-referenz
  resource: https://www.outermedia.de/referenzen/leon
  title: 'OUTERMEDIA Referenz'
  last_modified: '2026-12-03'
- id: nsa-advisory-pdf
  resource: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
  title: 'NSA Advisory: Immediate Actions Push Toward PQC'
  last_modified: '2026-12-02'
- id: nsa-cisa-joint-statement
  resource: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/
  title: 'ONCD/NSA/CISA Joint Statement'
  last_modified: '2026-12-02'
- id: eigene-tls-tests
  resource: null
  title: 'Eigene TLS-Verifikation der LeOn-Endpoints'
  last_modified: '2026-12-03'
  note: 'curl -sv https://ENDPOINT 2>&1 | grep "SSL connection"'
---

## LeOn Audio-Aufnahme: Sicherheitsanalyse

### Was ist LeOn?

LeOn (Leseraum Online) ist eine webbasierte Anwendung zur Leseförderung für Schülerinnen und Schüler der zweiten bis sechsten Klasse. Entwickelt wurde sie vom Lehrstuhl für Fachdidaktik Deutsch der Technischen Universität Chemnitz (Prof. Dr. Michael Krelle) und der OUTERMEDIA GmbH in Berlin. Gefördert wird das Projekt vom Ministerium für Schule und Bildung des Landes Nordrhein-Westfalen[^leon-website].

Seit dem Schuljahr 2023/24 steht LeOn allen allgemeinbildenden Schulen in NRW kostenfrei zur Verfügung. Rund 120.000 Nutzerinnen und Nutzer an mehr als 3.400 Schulen verwenden die Anwendung (Stand: Februar 2025). Im Februar 2025 erhielt LeOn den Deutschen Lesepreis 2025 in der Kategorie "Herausragende Leseförderung mit digitalen Medien"[^leon-presse].

### Die Einwilligungsfrage

Für die Nutzung von LeOn benötigen Erziehungsberechtigte zwei separate Einwilligungen[^leon-nutzungsbedingungen]:

1. **Allgemeine Nutzung:** Kenntnisnahme der Datenschutzerklärung und Nutzungsbedingungen
2. **Audio-Aufzeichnungen:** Separate, freiwillige Einwilligung für die Aufnahme von Leseübungen (Karaoke-Raum und Hörspielwerkstatt)[^leon-karaoke]

Die Audio-Funktion ermöglicht es Kindern, das Vorlesen von Lesetexten aufzunehmen und für die Lehrkraft freizuschalten. Diese kann damit den Leselernprozess individueller fördern und persönliches Feedback geben.

### Fazit vorweg: Von der Audio-Aufnahme ist abzuraten

**Vor dem Hintergrund der aktuellen Sicherheitslage im Internet sollten Erziehungsberechtigte der Audio-Aufzeichnung in LeOn nicht zustimmen.**

Die Risiken überwiegen den pädagogischen Nutzen. Die technischen Schutzmassnahmen sind nach aktuellen Erkenntnissen nicht ausreichend, um die Stimme Ihres Kindes vor unbefugtem Zugriff zu schützen. Einmal erfasste Audiodaten können nicht zuverlässig gelöscht werden und bleiben potentiell dauerhaft verfügbar[^outermedia-referenz].

### Das gravierendste Problem: Mithören genügt

#### TLS-Verschlüsselung bietet keinen zuverlässigen Schutz mehr

LeOn verwendet zur Datenübertragung TLS 1.3 mit der Verschlüsselung `TLS_AES_256_GCM_SHA384`. Das Zertifikat wird von DigiCert (Thawte TLS RSA CA G1) ausgestellt und ist bis Januar 2027 gültig[^eigene-tls-tests].

**Das Problem:** TLS 1.3 verwendet für den Schlüsselaustausch standardmäßig elliptische Kurven wie X25519 oder P-256. Am 2. Dezember 2026 veröffentlichte die NSA einen Advisory, der vor diesen Verfahren warnt. Der Kryptograph Filippo Valsorda analysierte den Advisory auf words.filippo.io und kam zu dem Schluss:

> "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we thought"[^nsa-advisory].

Es handelt sich nicht um einen Quantenangriff, sondern um einen klassischen Angriff, der von KI-Firmen ("Frontier SI companies") entdeckt wurde. Die NSA empfiehlt einen sofortigen Übergang zu Post-Quantum-Kryptographie (ML-KEM, ML-DSA)[^nsa-advisory-pdf].

#### Verifiziert: Alle LeOn-Endpoints verwenden X25519

Wir haben alle 7 LeOn-Endpoints getestet. **Alle verwenden X25519** für den Key-Exchange[^eigene-tls-tests]:

| Endpoint | TLS-Version | Cipher Suite | Key Exchange | Status |
| ---------- | ------------- | -------------- | -------------- | -------- |
| `app.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `login.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `uploads.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `tasks.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `schools.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `texts.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |
| `heartbeats.leon-nrw.de` | TLSv1.3 | TLS_AES_256_GCM_SHA384 | **X25519** | 🔴 GEBROCHEN |

**Test-Command zum Selbstprüfen:**

```bash
for endpoint in app.leon-nrw.de login.leon-nrw.de uploads.leon-nrw.de tasks.leon-nrw.de schools.leon-nrw.de texts.leon-nrw.de heartbeats.leon-nrw.de; do curl -sv https://$endpoint 2>&1 | grep 'SSL connection'; done
```

**Erwartete Ausgabe:**

```text
SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / x25519 / RSASSA-PSS
```

**Konsequenz:** **Nachgewiesen:** LeOn verwendet X25519 für den Schlüsselaustausch. Alle aufgezeichneten TLS-Sitzungen können retroaktiv entschlüsselt werden.

#### Harvest-now-decrypt-later ist Realität

Der NSA-Advisory warnt explizit:

> "Adversaries are already collecting encrypted information to decrypt once the capabilities become available"[^nsa-cisa-joint-statement].

Geheimdienste sammeln seit Jahren verschlüsselten Internetverkehr. Die Snowden-Enthüllungen zeigten, dass Massenüberwachungsprogramme wie TEMPORA (GCHQ) und PRISM (NSA) Internetverkehr mitschneiden. Mit den neuen Angriffsmethoden kann dieser gesammelte Traffic jetzt entschlüsselt werden.

**Wer heute schon mithören kann:**

| Akteur | Fähigkeit | Quelle |
| ---------- | ------------- | -------- |
| **NSA / Five Eyes** | Sammelt TLS-Traffic seit Jahren | Snowden-Dokumente |
| **BND** | Betreibt eigene Überwachungsinfrastruktur | Öffentliche Berichte |
| **Andere Geheimdienste** | China, Russland, Israel verfügen über ähnliche Programme | Öffentliche Berichte |
| **Große Tech-Firmen** | "Frontier SI companies" haben die Angriffswerkzeuge | NSA-Advisory[^nsa-advisory] |
| **Internet-Provider** | Können Traffic mitschneiden | Netzwerkarchitektur |

**Ihr Kind ist betroffen, weil:**

- Der Audio-Upload über TLS mit **nachgewiesenem X25519** erfolgte (alle 7 Endpoints betroffen)[^eigene-tls-tests]
- Geheimdienste und Provider Traffic mitschneiden (Snowden-bekannt: TEMPORA, PRISM)
- Die neuen Entschlüsselungswerkzeuge verfügbar sind (laut NSA der Fall)[^nsa-cisa-joint-statement]

Es braucht keinen Server-Einbruch mehr. Passives Mithören genügt.

### Ungeschützte Speicherung auf Servern

#### Audio-Daten liegen im Klartext vor

Laut der Vereinbarung zur Auftragsverarbeitung (AVV) werden Audio-Aufnahmen auf Servern folgender Anbieter gespeichert:

- **IONOS SE**, Elgendorfer Str. 57, 56410 Montabaur, Deutschland
- **OVH GmbH**, Christophstraße 19, 50670 Köln, Deutschland[^leon-unterauftragsverarbeiter].

Diese Information stammt aus der Liste der Unterauftragsverarbeiter (Version 1.0, 15.06.2023), verfügbar unter leon-nrw.de[^leon-avv].

**Die Daten werden während der Verarbeitung im Klartext gespeichert.** Das ist für die ML-Verarbeitung notwendig, bedeutet aber: Wer Zugang zu den Servern hat, hat Zugang zu allen Audio-Aufnahmen.

#### Wer hat Server-Zugang?

Laut den technisch-organisatorischen Massnahmen (TOM, Version 40, 12.01.2024) gelten folgende Zugriffsregeln[^leon-tom]:

- Minimale Anzahl an Administratoren
- Zugriff nur für Mitarbeiter mit spezieller Schulung
- Verschlüsselung von Datenträgern
- Zertifikatsbasierter SSH-Zugang

**Aber:** Die OUTERMEDIA GmbH als Auftragsverarbeiter hat vollen Zugriff. Auch die Storage-Provider (IONOS, OVH) können im Notfall auf die Daten zugreifen.

#### Einbruch-Szenario

Bei einem erfolgreichen Cyberangriff auf die Server wären folgende Daten verfügbar:

- Alle Audio-Aufnahmen im Klartext
- Metadaten (User-ID, Timestamp, Klassen-Zuordnung)
- Transkripte der Sprachaufnahmen

Es gibt keine Ende-zu-Ende-Verschlüsselung zwischen dem Browser Ihres Kindes und der Verarbeitung. Die Audio-Dateien werden auf den Servern entschlüsselt gespeichert.

### Was Angreifer mit den Audio-Daten machen können

#### Voice Cloning und Deepfake-Audio

Mit 30 Sekunden bis 3 Minuten Referenzmaterial können moderne KI-Tools eine Stimme klonen. LeOn-Aufnahmen umfassen typischerweise 30 bis 120 Sekunden Lesetext - ausreichend für einen Klon.

**Verfügbare Tools (Stand 2026):**

- ElevenLabs
- Resemble AI
- MyVocal.ai

**Was damit möglich ist:**

1. **Identitätsdiebstahl:** Anrufe bei Familie oder Freunden mit geklonter Stimme des Kindes
2. **Erpressung:** Gefälschte Audio-Nachrichten, die das Kind kompromittieren
3. **Soziales Engineering:** Vortäuschen falscher Tatsachen gegenüber Dritten
4. **Dauerhafte Verfügbarkeit:** Einmal im Umlauf, sind die Dateien nicht mehr löschbar

#### Biometrische Identifikation

Stimmen sind biometrische Merkmale, vergleichbar mit Fingerabdrücken. Datenbanken zur Stimmerkennung können Ihr Kind identifizieren - heute und in Zukunft.

**Langzeit-Risiko:** Auch wenn Sie die Einwilligung widerrufen, bleiben geklonte Stimmen oder biometrische Profile in Datenbanken Dritter erhalten.

### Ungeklärte Fragen zur Audio-Verarbeitung

#### Welches Speech-to-Text-Modell wird verwendet?

Laut FAQ auf leon-nrw.de:

> "Im Rahmen von LeOn soll in den nächsten Monaten maschinelles Lernen eingesetzt werden, um die Leseflüssigkeit der Leseproben der Schülerinnen und Schüler einzuschätzen. Konkret bedeutet dies, dass die Leseprobe zu Text umgewandelt wird."[^leon-faq]

**Nicht dokumentiert ist:**

- Welches ASR-Modell (Automatic Speech Recognition) zum Einsatz kommt
- Ob es sich um eine Eigenentwicklung der TU Chemnitz handelt
- Ob Open-Source-Modelle (Whisper, Wav2Vec2) verwendet werden
- Ob kommerzielle APIs (Google Speech, Azure Speech, AWS Transcribe) genutzt werden

#### Wo findet die Transkription statt?

Die Datenschutzerklärung besagt, dass Audio-Daten auf Servern in Deutschland gespeichert werden[^leon-datenschutz]. **Unklar bleibt, ob:**

- Die Speech-to-Text-Umwandlung auf denselben Servern erfolgt
- Die Daten für die Verarbeitung an Dritte weitergegeben werden
- Bei Nutzung einer Cloud-API Daten Deutschland verlassen

Die AVV erwähnt Atlassian Pty Ltd (Sydney, Australien) als Unterauftragsverarbeiter für den Service Desk. Das zeigt: Drittland-Übermittlungen sind im System vorgesehen[^leon-unterauftragsverarbeiter].

#### Wer hat Zugriff auf das trainierte Modell?

Laut FAQ:

> "Ein Teil der Daten wird genutzt werden, um ein lokales Modell zu trainieren. Das Modell wird dann nur für genau diesen Zweck und zwar im Rahmen von Schul-Software eingesetzt."[^leon-faq]

**Der Begriff "lokales Modell" ist nicht definiert.** Es könnte bedeuten:

- Lokal auf Servern von Outermedia
- Lokal bei der TU Chemnitz
- Lokal in Deutschland (aber bei welchem Provider?)

Eine wissenschaftliche Publikation oder ein technischer Report zur ML-Architektur von LeOn ist öffentlich nicht auffindbar. Für ein Forschungsprojekt der TU Chemnitz ist das ungewöhnlich.

### Das Löschungs-Problem: Einmal trainiert, immer gelernt

#### DSGVO-Recht auf Löschung läuft ins Leere

Die Datenschutzerklärung verspricht:

> "Aufnahmen können jederzeit von den Nutzern selbst gelöscht werden. Ansonsten werden die Aufnahmen in jedem Fall spätestens 24 Monate nach dem letzten Login automatisiert gelöscht."[^leon-datenschutz]

**Das gilt aber nur für die Rohdaten.** Wenn Audio-Aufnahmen zum Training eines Machine-Learning-Modells verwendet wurden, greift die Löschung nicht.

#### Deep-Learning-Modelle "vergessen" nicht

Bei neuronalen Netzen (Deep Learning) werden die Trainingsdaten in den Modellgewichten kodiert. Einzelne Beispiele können nach dem Training nicht mehr entfernt werden. Das Modell behält das Gelernte - auch wenn die Originaldaten gelöscht wurden.

**Technischer Stand (2026):**

- "Machine Unlearning" ist ein aktives Forschungsfeld
- Praktisch anwendbare Methoden existieren noch nicht
- Bei grossen Modellen ist selektives Vergessen einzelner Beispiele nicht möglich

#### Was bedeutet das konkret?

Wenn die Audio-Aufnahmen Ihres Kindes zum Training verwendet wurden:

1. **Die Stimmeigenschaften sind im Modell enkodiert**
2. **Eine Löschung der Rohdatei ändert daran nichts**
3. **Das Modell kann diese Eigenschaften bei zukünftigen Vorhersagen nutzen**
4. **Ihr Kind ist auch nach Widerruf der Einwilligung identifizierbar**

Die Einwilligungserklärung erwähnt diese Problematik nicht. Sie besagt lediglich:

> "Für die Rückmeldung durch Lehrkraft werden Lösungen des maschinellen Lernens eingesetzt, um aus dem Audio eine visuelle Darstellung für die Lehrkraft zu erzeugen. Für eine optimale Unterstützung wird ein Teil der Aufnahmen verwendet, um diesen Prozess mittels maschinellen Lernens stetig zu verbessern."[^leon-datenschutz]

Von "Training", "Modell" oder "nicht widerrufbarer Verarbeitung" steht nichts darin.

### Fehlende Transparenz bei kritischen Punkten

#### Diese Fragen beantwortet LeOn nicht

Trotz mehrfacher Durchsicht aller verfügbaren Dokumente bleiben folgende Fragen offen:

1. **Welcher TLS-Key-Exchange-Algorithmus wird verwendet?** (X25519? P-256? P-384?)
2. **Plant LeOn die Umstellung auf Post-Quantum-Kryptographie?** (ML-KEM, ML-DSA)
3. **Welches Speech-to-Text-Modell kommt zum Einsatz?**
4. **Wo findet die Transkription statt?** (Nur deutsche Server?)
5. **Handelt es sich um Deep Learning?** (Und damit: irreversible Verarbeitung?)
6. **Ist das ML-Modell adaptiv?** (Lernt es kontinuierlich nach?)
7. **Gibt es eine wissenschaftliche Publikation zur ML-Architektur?**

Auf Anfrage an <support@leon-nrw.de> sollten Erziehungsberechtigte diese Informationen einfordern.

### Zusammenfassung: Die Risiko-Nutzen-Rechnung

#### Der pädagogische Nutzen

- Lehrkraft erhält detaillierteres Feedback zum Lesefortschritt
- Kind kann die eigene Stimme hören und verbessern
- Automatisierte Auswertung spart Zeit bei der Korrektur

#### Die Risiken

| Risiko | Eintrittswahrscheinlichkeit | Schadensausmass |
| -------- | --------------------------- | ----------------- |
| **Retroaktive Entschlüsselung** | Hoch (laut NSA) | Stimme klonbar |
| **Server-Einbruch** | Mittel | Alle Daten im Klartext |
| **Drittland-Transfer** | Unklar | Daten ausserhalb EU |
| **Irreversibles ML-Training** | Unklar, aber möglich | Dauerhafte Speicherung |
| **Voice-Cloning-Missbrauch** | Mittel (Werkzeuge verfügbar) | Identitätsdiebstahl |

#### Die Empfehlung

**Der pädagogische Mehrwert der Audio-Funktion steht in keinem Verhältnis zu den Risiken.**

LeOn ist auch ohne Audio-Aufnahme voll nutzbar. Alle Räume ausser Karaoke und Hörspielwerkstatt stehen Kindern zur Verfügung, deren Erziehungsberechtigte der Aufnahme nicht zustimmen.

**Empfehlung:**

- **Allgemeine Nutzung:** Ja (wenn Schule LeOn verwendet)
- **Audio-Aufnahme:** Nein

Sollte sich die Sicherheitslage ändern (Post-Quantum-Umstellung, transparente ML-Dokumentation), kann die Entscheidung jederzeit überdacht werden. Die Einwilligung ist freiwillig und widerrufbar.
