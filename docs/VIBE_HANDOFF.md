# WiCAN — overdracht aan lokale Mistral Vibe

Peildatum: 7 december 2026. De repository is op deze datum uitgelezen; praktijktests hieronder komen uit eerdere sessies en zijn geen nieuwe hardwarecontrole.

## Doel en projectgrens

Eigen MQTT-integratie voor WiCAN en WiCAN Pro in Home Assistant. Jeroen wil Vibe met zijn bestaande lokale modelsetup gebruiken voor overleg en ontwikkeling. Er is geen nieuwe Vibe-modelconfiguratie nodig. Deze repository is niet de firmwarebroncode en niet Smart EV Charging.

Repository: https://github.com/ProtonJeroen/Wican-HomeAssistant-integration

## Gecontroleerde status

- Main bevat integratieversie **0.1.1**.
- **PR #3, versie 0.1.2**, staat nog open en is niet samengevoegd: https://github.com/ProtonJeroen/Wican-HomeAssistant-integration/pull/3
- Die PR voegt optionele HV-accuspanning, signed accustroom, netto accuvermogen en de diagnostische sensor Bereikbaar toe.
- Eerdere validatie van die PR: 26 unit tests en een Home Assistant 2025.2 smokecheck geslaagd. Dit zijn historische resultaten; controleer de huidige PR en voer tests opnieuw uit bij codewijzigingen.
- Nieuwe sensoren zijn niet als geïnstalleerd of live gevalideerd bevestigd. Behandel een open PR niet als functionaliteit van main.
- README bevat nog vroege opmerkingen over ontbrekende praktijktests. In de gesprekshistorie is het ontvangen van SOC en laadstatus via de eigen integratie wél aangetoond; dat is geen volledige end-to-end-certificering.

## Structuur en gedrag

`custom_components/wican_mqtt/`:
- `config_flow.py`: UI-configuratie, opties, unieke apparaat-ID en topicvalidatie.
- `runtime.py`: MQTT-abonnementen, spanningsaanvragen, beschikbaarheid, timers en opruimen.
- `protocol.py`: JSON-parsing, getal/boolean-validatie en freshness van waarden.
- `sensor.py`: spanning en percentages; 0.1.2 bevat ook de optionele vermogensmetingen.
- `binary_sensor.py`: stekker en laadstatus; 0.1.2 bevat Bereikbaar.
- `entity.py`: apparaatkoppeling en listeners.

Vier sensoren en drie binaire sensoren in 0.1.1. SOC_D is dashboard-SOC, SOC is BMS-SOC. Laatst bekende percentages blijven bewaard met `last_measured_at`, `data_fresh` en `value_source`. Spanning en laadstatus verlopen standaard na 180 seconden zonder verse meting.

Een `get_vbatt`-antwoord wordt alleen binnen het aanvraagvenster geaccepteerd. Bij geen verse gegevens wordt hoogstens eenmaal per vijf minuten geprobeerd. Timers en subscriptions moeten bij unload worden opgeruimd.

## MQTT en namen

Nieuwe Pro-voorbeelden gebruiken `wican-pro/`. Historisch werkende status- en voertuigtopics gebruiken ook `wicanpro/` zonder koppelteken. Exacte topics zijn instelbaar; automatisch hernoemen verbreekt de koppeling.

Voorbeelden met fictieve ID:
- status: `wican-pro/aabb11223344/can/status`
- SOC_D: `wican-pro/ioniq/soc_d`, payload `{"SOC_D":40,"timestamp":1794431713}`
- overige voertuigkeys: SOC, SOH, CHARGER_CONNECTED, CHARGING, CHARGING_DC.
- hardwarecommando bij 4.52p: `wican/aabb11223344/cmd`, payload `{"cmd":"get_vbatt"}`, QoS 0, retain false.
- antwoord: `wican/aabb11223344/rsp`, key `battery_voltage`.

Het retained `/battery`-bericht uit 4.52p kan oud zijn: die waarde wordt bij verbinden gepubliceerd. Gebruik het niet als bewijs dat de spanning ververst.

## Auto en eerdere praktijkbevindingen

Hyundai Ioniq Electric 28 kWh met profiel Hyundai: Ioniq2017. Easee Charge Lite, maximaal 16 A eenfase (ongeveer 3,6 kW). De 12V-accu en HV-tractieaccu zijn verschillende metingen.

Bekende voertuigconfiguratie:
- Vehicle Specific PIDs ingeschakeld, interval 5000 ms.
- Specific Initialisation: `ATSP6;ATSH7E4;ATST96;`.
- CHARGING: PID `2101`, expression `B14:7`.
- SOC_D: PID `21057`, expression `B39/2`.
- In de CHARGING-regel is als proef dezelfde string ook bij PID Init ingesteld.
- Low-Voltage Behavior stond tijdens de diagnose op Disable. Dat is een historische testinstelling, geen algemeen advies voor permanent parkeren.
- Wifi was Station. SmartConnect was daarmee geen aangetoonde oorzaak.

Eerst verschenen voertuigmetingen alleen na Test, met daarna oude retained berichten. Later lieten UDP-logs automatische aanvragen én antwoorden zien. Vervolgens waren verse MQTT-updates om de vijf seconden zichtbaar. Stoppen gaf nog CHARGING=0; updates stopten daarna en begonnen bij laden weer vanzelf. De precieze oorzaak van het eerdere vastlopen is niet bewezen.

## Actuele prioriteit: huidige firmware testen

Jeroen heeft aangepaste firmware geparkeerd en wil eerst de huidige officiële **4.52p** betrouwbaar laten slapen, ontwaken en tijdens laden laten werken. Niet aannemen dat de experimentele firmware is geïnstalleerd.

Uit de aangeleverde 4.52p-broncode:
- slaap-/weklogica gebruikt 12V-spanning, geen CHARGING-PID;
- wekgrens is Sleep Voltage + 0,1 V (13,1 V geeft dus 13,2 V);
- wifi en CAN worden bij normale slaap uitgezet;
- periodiek ontwaken bestaat, maar is niet hetzelfde als continu wakker blijven tijdens laden;
- Low-Voltage Behavior onder Automate pauzeert uitlezen en is een andere instelling dan Sleep Mode.

Laatst voorgestelde proef: Sleep Enable, Sleep Voltage 13,1 V, Sleep After 15 minuten, periodiek ontwaken aanvankelijk uit. Niet bevestigd dat die instellingen daadwerkelijk zijn toegepast of dat de nachtproef is voltooid. Controleer eerst actuele firmwareversie, instellingen, verse spanning gedurende laden en resetgeschiedenis. Oude retained berichten of een oude HA-sensorwaarde mogen niet als actuele spanning tellen.

Verlaag de slaapgrens niet blind om laden te overbruggen: de 12V-spanning bij laden en bij parkeren kan overlappen. Regelmatig MQTT publiceren voorkomt in deze firmware geen spanningsgestuurde slaap.

## Experimentele firmware: apart spoor

Er is eerder een lokale kandidaat 4.52p1 onderzocht en gebouwd tegen ESP-IDF 6.0.2 voor Pro/ESP32-S3. De fixes richtten zich op een ongetimede beveiligingsslaap, herhaald uitschakelen, een verstoorde wake-pending-toestand en ADC-fouten. Een hosttest of geslaagde build toont niet aan dat de nachtelijke storing is opgelost. Er is geen bevestiging van installatie of hardwareacceptatie.

Een aanvankelijke componenthashfout bij de MeatPi CH34x-driver bleek een LF/CRLF-verschil; dezelfde Git-bron met CRLF gaf exact de oorspronkelijke lockhash. Bij SQLite speelde hetzelfde. Schakel integriteitscontrole niet uit. De integratierepo bevat dit firmwareproject niet. Zoek en controleer de bronbestanden en provenance opnieuw voordat je ooit dit spoor hervat.

## Vermogen en latere capaciteitsschatting

Zie voor het werk aan vermogen de documentatie in PR #3. De daar gebruikte 4.52p Pro-formules zijn specifiek voor ruwe Ioniq 28 kWh-responses mét transportbytes:
- spanning: `[B18:B19]/10`
- BMS-stroom: `(S15*256+B17)/10`
- netto vermogen, positief naar de accu: `(0-(S15*256+B17))*[B18:B19]/100000`

De onderbreking tussen B15 en B17 is bewust: B16 is een transportbyte. Bij een andere firmware/parser de indices opnieuw controleren. De drie formules zijn historisch uitgevoerd met de firmware-expression-parser: 352,3 V en -8,4 A geven +2,95932 kW. Live validatie van de nieuwe sensoren is nog nodig.

Jeroen wil uiteindelijk kWh over een laadsessie en een schatting van bruikbare capaciteit/SOH. Niet geïmplementeerd. Gebruik daarvoor een groot SOC-bereik, meerdere sessies, consistente SOC-bron en geldige meetdekking; noem dit een schatting, geen exacte SOH. Onderbrekingen niet als nulvermogen integreren.

## Starten op de lokale pc

Gebruik de bestaande lokale Vibe-startmethode en modelprovider. Open Vibe vanuit deze checkout. AGENTS.md is projectinstructie; dit overdrachtsbestand geeft de geschiedenis. Wijzig geen globale modelinstellingen voor deze repo.

Eerste opdracht aan Vibe:

> Lees AGENTS.md, docs/VIBE_HANDOFF.md, README.md en de relevante broncode. Controleer mijn werkboom en huidige versie. Maak onderscheid tussen main 0.1.1 en de nog open PR voor 0.1.2. Vat de actuele status samen en geef de eerstvolgende gerichte diagnose voor slapen/ontwaken tijdens laden met de huidige firmware. Wijzig nog geen code of apparaatinstellingen.

Vervolg na de statuscontrole met een concrete opdracht. Er is geen toegang tot de live auto of Home Assistant aangenomen. Vraag alleen ontbrekende actuele gegevens die nodig zijn voor de gekozen diagnose.
