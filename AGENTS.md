# Projectinstructies voor Vibe en andere code-assistenten

## Start van een sessie

Lees eerst `docs/VIBE_HANDOFF.md`, `README.md`, de actuele manifestversie en de relevante broncode. Controleer `git status --short --branch` en bestaande wijzigingen voordat je iets bewerkt. Deze repo bevat de Home Assistant-integratie; WiCAN-firmware is een afzonderlijk project.

## Samenwerking

- Antwoord aan Jeroen in het Nederlands. Gebruik versienummers in voortgangsupdates.
- Gebruik de bestaande lokale Vibe-provider/modelconfiguratie. Schakel niet zelfstandig over naar een cloudmodel, externe AI-API of MCP-koppeling.
- Voer gevraagde implementaties door zonder voor iedere routinekeuze opnieuw toestemming te vragen. Meld een concrete blokkade of ontbrekende noodzakelijke informatie.
- Werk op een eigen taakbranch. Bewaar bestaande lokale wijzigingen. Geen directe pushes naar beschermd main, force-pushes, merges of releases zonder opdracht.
- Installatie op Home Assistant, instellingen op de auto wijzigen of firmware flashen zijn aparte handelingen; voer die alleen uit op verzoek.
- Publiceer geen echte apparaat-ID's, MAC-adressen, interne adressen, MQTT-wachtwoorden, HA-tokens, configuratiebackups of onbewerkte logs. Gebruik fictieve voorbeelden.
- Geen nieuwe licentie toevoegen zonder keuze van de eigenaar.

## Technische afspraken

- Domein is `wican_mqtt`. Houd dit gescheiden van de oorspronkelijke `wican`-integratie en Smart EV Charging.
- WiCAN en WiCAN Pro zijn afzonderlijke apparaten met stabiele unieke ID's. Gewenste prefix voor nieuwe Pro-topics is `wican-pro/`. Migreer bestaande werkende topics niet stilzwijgend.
- Firmware 4.52p heeft vaste `wican/<id>/cmd`- en `rsp`-topics, ook op Pro. Een aanpasbaar status-topic verandert die niet.
- Maak onderscheid tussen laatst bekende waarden, verse metingen en bereikbaarheid. Retained berichten zijn geen nieuwe meting.
- SOC_D en SOC zijn verschillende voertuigmetingen. Niet herschalen, verwisselen of mengen zonder onderbouwde opdracht.
- Verval van laadstatus en spanning mag niet met oud SOC-verkeer worden verlengd. Herstelde percentages behouden hun meettijd.
- Geen automatisch 0 kW bij ontbrekende gegevens; onbekend is niet nul.
- MQTT-commando's standaard niet retained. Een MQTT-aanvraag wekt een WiCAN zonder wifi niet.
- Slaapstand nooit afleiden als zekerheid uit alleen offline/bereikbaarheid. Noem dit bereikbaarheid zolang geen expliciete slaapmelding bestaat.
- Firmwarewijzigingen en integratiewijzigingen afzonderlijk beoordelen en testen. Een geslaagde build is geen bewijs van hardwarestabiliteit.

## Validatie en overdracht

Voor Python-wijzigingen:
```sh
python3 -m unittest discover -s tests -p 'test_*.py' -v
python3 -m compileall -q custom_components
```
`tests/ha_smoke.py` vereist een aparte omgeving met Home Assistant; voer die uit wanneer beschikbaar en vermeld anders dat die controle ontbreekt. Installeer HA niet in een bestaande globale Pythonomgeving. Gebruik de CI-configuratie als bron voor de vereiste Pythonversie.

Voeg regressietests toe voor gewijzigd gedrag, met name MQTT parsing, signed vermogen, topicisolatie, freshness, herladen/verwijderen en offline/online-overgangen. Documentatiewijzigingen vereisen geen nieuwe gedragstests.

Rapporteer wat is veranderd, welke checks daadwerkelijk zijn uitgevoerd, wat nog niet live is getest en de volgende concrete stap. Houd deze instructies en de overdracht actueel bij materiële wijzigingen.
