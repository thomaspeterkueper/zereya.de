# Rechtliche Bauvorgaben für den Webauftritt – zereya.de

```
Status:  Entwurf – nicht verbindlich, keine Rechtsberatung; Übernahme entscheidet Thomas
Stand:   2026-11-30
Anlass:  EXT-KG-ZEREYA-20261128-002 (Bauvorgabe) und EXT-KG-ZEREYA-20261128-001 (BFSG-Anwendungsbereich, offen)
Evidenz: kueper-knowledge-graph/research/candidates/RES-20260919-43549FCF.md (Research Candidate, nicht-kanonisch)
```

Diese Vorgaben gelten ab dem ersten Commit des Webauftritts. Sie betreffen ausschließlich Technik,
Datenverarbeitung und Gestaltung der Website – der Kanon der Zereya-Saga bleibt unberührt. Sie sind
kein geprüfter Rechtstext; vor dem Launch ist eine juristische Prüfung nötig.

Grundsatz: **Datenminimierung**. Ein neu gebauter Auftritt ohne Cookies, Tracking und Dritt-Embeds ist
nahezu kostenlos; das Nachrüsten von Consent-Banner, Barrierefreiheit oder fehlenden Pflichtangaben ist
teuer und abmahnanfällig.

## Drei Pflichten, drei Auslöser

| Pflicht | Auslöser | Folge für zereya.de |
|---|---|---|
| Anbieterkennzeichnung (§ 5 Abs. 1 DDG; Auffangnorm § 18 Abs. 1 MStV) | geschäftsmäßiger digitaler Dienst – Selbstvermarktung einer Buchreihe gilt regelmäßig als geschäftsmäßig; sonst jedes nicht rein private Telemedium | Impressum Pflicht, unabhängig von jeder Datenverarbeitung |
| Informationspflicht (Art. 13 DSGVO) | Verarbeitung personenbezogener Daten – schon die Server-Logfiles (IP-Adresse, Zeitstempel, User-Agent, Referrer) | Datenschutzerklärung Pflicht, auch für eine rein informierende Seite |
| Einwilligung (§ 25 Abs. 1 TDDDG) | Speichern oder Auslesen von Informationen auf dem Endgerät (Cookies, localStorage, Pixel, Skripte Dritter), auch ohne Personenbezug | entfällt, solange die Architektur unten eingehalten wird |

Die Einordnung folgt `kueper-ecosystem/docs/onboarding-template.md` §5 (Stand 29.11.2026).

## (a) Impressum nur aus der Legal Registry

- Pflichtangaben kommen ausschließlich aus **`kueper-knowledge-graph/registry/legal/impressum-master.json`**,
  gerendert, nicht kopiert. zereya.de ist dort als Konsument `SYS:KUEPER:zereya` eingetragen.
- Inhalt nach § 5 Abs. 1 DDG: vollständiger Vor- und Nachname (kein Pseudonym, kein Kürzel), ladungsfähige
  Anschrift (kein Postfach), erreichbare E-Mail-Adresse; weitere Angaben nur, soweit die Registry sie führt.
- Erreichbarkeit: von jeder Unterseite in höchstens zwei Klicks, dauerhaft im Footer.
- Keine eigenen Masterdaten in diesem Repository. Änderungswünsche laufen als External Task an `KG`.

## (b) Datenschutzerklärung aus der Legal Registry

- Quelle: `kueper-knowledge-graph/registry/legal/datenschutz.de.md` (nennt zereya.de bereits im
  Geltungsbereich; der dortige Vermerk „Stand von zereya.de ist vor Veröffentlichung gesondert zu
  verifizieren“ ist vor dem Launch abzuarbeiten).
- Sie muss den Ist-Zustand abdecken: Server-Logfiles (Art. 6 Abs. 1 lit. f DSGVO), Hoster als
  Auftragsverarbeiter, Speicherdauer der Logs, Betroffenenrechte, Beschwerderecht. Weicht der Ist-Zustand
  ab, External Task an `KG` – nicht hier ergänzen.

## (c) Architekturentscheidung: keine Endgerätezugriffe, keine Dritten

Verbindlich für den Bau, Abweichung nur mit dokumentierter Entscheidung von Thomas:

- **keine Cookies** und kein localStorage/sessionStorage für Inhalte oder Messung,
- **keine externen Schriftarten** (Schriften selbst ausliefern),
- **kein Tracking**, keine Analytics, keine Werbe- oder Social-Pixel,
- **keine Dritt-Embeds** (Video, Karten, Social Media, Kommentarwidgets); stattdessen Link oder
  selbst gehostete Medien.

Damit entsteht keine Einwilligungspflicht nach § 25 TDDDG und kein Consent-Banner. Wird später doch
etwas davon gebraucht: vorher prüfen, ob § 25 Abs. 2 TDDDG (unbedingt erforderlich) greift; sonst
gleichwertige Annehmen-/Ablehnen-Optionen ohne Vorauswahl.

## (d) Barrierefreiheit als Default

- Jede Komponente gilt erst als fertig, wenn sie **WCAG 2.2 AA** erfüllt: semantisches HTML,
  ausreichende Kontraste, vollständige Tastaturbedienung mit sichtbarem Fokus, Alternativtexte,
  zugängliche Formulare.
- Das ist eine **selbst gesetzte Qualitätsvorgabe**. Ob daraus zusätzlich eine Pflicht nach BFSG
  wird, hängt am Vertriebsmodell (unten, EXT-KG-ZEREYA-20261128-001).

## (e) Redaktioneller Bereich

Kommt ein journalistisch-redaktionell gestaltetes Angebot hinzu (etwa ein Blog mit Beiträgen zu
Zeitgeschehen oder Meinung), ist § 18 Abs. 2 MStV (benannter Verantwortlicher) **vor** dem Start
gesondert zu prüfen.

## Offen: BFSG-Anwendungsbereich (EXT-KG-ZEREYA-20261128-001)

Die Pflichten nach BFSG/BFSGV hängen an zwei Angaben, die nur Thomas machen kann
(Rückfrage in `external-tasks/parked/EXT-KG-ZEREYA-20261128-001.md`):

| Vertrieb digitaler Ausgaben | Unternehmensgröße | BFSG-Status (nach Research Candidate) |
|---|---|---|
| kein Verkauf über zereya.de (nur Information, Links zu Händlern) | – | außerhalb des Anwendungsbereichs; Barrierefreiheit bleibt Qualitätsvorgabe (d) |
| E-Books oder Shop direkt über zereya.de | Kleinstunternehmen (< 10 Beschäftigte und ≤ 2 Mio. € Umsatz oder Bilanzsumme, § 3 Abs. 3 BFSG) | für Dienstleistungen ausgenommen; Ausnahme gilt nicht für Produkte |
| E-Books oder Shop direkt über zereya.de | oberhalb der Schwelle | voll erfasst: BFSG/BFSGV, § 18 BFSGV für E-Books, Informationspflicht nach Anlage 3 BFSG |
| nur über Drittplattformen | – | im Research Candidate nicht abschließend bewertet; vor dem Start gesondert prüfen, insbesondere für selbst gelieferte E-Book-Dateien (§ 18 BFSGV) |

Vorbehalte: Die Abgrenzung „reine Informationsseite außerhalb des BFSG“ ist nicht höchstrichterlich
geklärt. EN 301 549 V4.1.1 (WCAG 2.2 AA) war am 28.11.2026 noch nicht im Amtsblatt zitiert; vor dem
Launch den Stand prüfen.

## Prüfung vor dem Launch

- [ ] Impressum aus `impressum-master.json` gerendert, in höchstens zwei Klicks erreichbar
- [ ] Datenschutzerklärung aus der Legal Registry, Vermerk zu zereya.de dort verifiziert
- [ ] keine Cookies, keine externen Schriften, kein Tracking, keine Dritt-Embeds (Netzwerk-Tab geprüft)
- [ ] WCAG 2.2 AA je Komponente abgehakt
- [ ] BFSG-Status entschieden (EXT-KG-ZEREYA-20261128-001)
- [ ] bei redaktionellem Bereich § 18 Abs. 2 MStV geprüft
- [ ] juristische Prüfung der Rechtstexte veranlasst
