# Revenue Engine: n8n-workflow

| Bestand | Workflow | Op de instance |
|---|---|---|
| `signaal-naar-conceptmail.json` | Revenue Engine: signaal naar conceptmail | fFzw4mtzsbw2fLni (niet geactiveerd) |

## Wat het doet

Dit is de webhook `revenue-engine-signaal` met `{ "bedrijf", "website", "signaal", "bron_url", "contact_rol" }`, bijvoorbeeld aangeroepen vanuit de Signal Monitor. Claude schrijft een eerste conceptmail (maximaal 90 woorden, NL of EN) die naar het signaal verwijst, zonder valse claims. De Code-node telt de woorden en voegt een `compliance_check` toe. Dat is een herinnering dat koude e-mail naar een persoonlijk werkadres in België voorafgaande toestemming vereist (art. XII.13 WER), dus gebruik een generiek adres of vraag eerst toestemming. De rij gaat naar een reviewsheet en de webhook antwoordt. **Er wordt nooit iets verstuurd.**

Kolommen van de reviewsheet (tabblad `Blad1`): `datum, bedrijf, website, signaal, bron_url, contact_rol, taal, onderwerp, conceptmail, woorden, te_lang, compliance_check, status`

## Importeren

1. Open n8n en kies **Workflows > Add workflow > Import from file**, en kies het JSON-bestand.
2. De credentials zijn uit de export gehaald (`"credentials": {}`), dus koppel ze opnieuw:
   - **Conceptmail met Claude**: Anthropic (op n8n Cloud werkt "Gateway credits"). Model `claude-sonnet-5-5`, **geen temperature instellen**.
   - **Naar reviewsheet**: Google Sheets OAuth2, en kies het document "Revenue Engine conceptmails".
3. Test met een fictieve payload en activeer pas daarna.
