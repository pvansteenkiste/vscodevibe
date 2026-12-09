# Azure VNet deployment

De workflow **Deploy Azure VNet** maakt handmatig een nieuw VNet met één subnet
in een bestaande Azure-resourcegroep. Hij controleert vooraf of een VNet met
dezelfde naam al bestaat en stopt dan. Het aanmaken van Azure-resources kan
kosten met zich meebrengen.

## Azure instellen

1. Maak een resourcegroep aan in de gewenste Azure-subscriptie.
2. Maak in Microsoft Entra ID een app-registratie en bijbehorende service
   principal (enterprise application).
3. Voeg bij de app-registratie onder **Certificates & secrets > Federated
   credentials** een GitHub Actions-credential toe met:
   - Organization: `pvansteenkiste`
   - Repository: `vscodevibe`
   - Entity type: **Branch**, naam `main`
   - Audience: `api://AzureADTokenExchange`
4. Ken de service principal de rol **Network Contributor** toe via **Access
   control (IAM)** op de bestaande resourcegroep. De roltoewijzing moet de
   subscriptie zijn die je hieronder instelt. Roltoewijzingen kunnen enige
   minuten nodig hebben om actief te worden.

De federated credential vertrouwt de subject
`repo:pvansteenkiste/vscodevibe:ref:refs/heads/main`. Bescherm daarom de
`main`-branch en beperk wie workflows kan wijzigen en starten: een workflow
op die branch kan de Azure-rechten van deze identiteit gebruiken.

## GitHub instellen

Voeg onder **Settings > Secrets and variables > Actions > Variables** deze
repositoryvariabelen toe:

| Variabele | Waarde |
| --- | --- |
| `AZURE_CLIENT_ID` | Application (client) ID van de app-registratie |
| `AZURE_TENANT_ID` | Directory (tenant) ID |
| `AZURE_SUBSCRIPTION_ID` | ID van de Azure-subscriptie met de resourcegroep |

Dit zijn identifiers, geen client secret. De workflow gebruikt GitHub OIDC;
er hoeft geen client secret in GitHub te worden opgeslagen. De workflow is
bedoeld voor de publieke Azure-cloud.

## Uitvoeren

Nadat de workflow op `main` staat: ga naar **Actions > Deploy Azure VNet > Run
workflow**, selecteer `main` en vul de bestaande resourcegroep, Azure-regio,
VNet-naam, VNet-CIDR, subnetnaam en subnet-CIDR in. Bijvoorbeeld: regio
`westeurope`, VNet-CIDR `10.42.0.0/16` en subnet-CIDR `10.42.1.0/24`.
Kies zelf adresruimtes die niet overlappen met bestaande of gekoppelde
netwerken; het subnet moet binnen de VNet-adresruimte vallen. De resourcegroep
wordt niet automatisch aangemaakt.

Alleen `main` mag deployen. Een tweede run met dezelfde VNet-naam in dezelfde
resourcegroep faalt bewust; voor wijzigingen aan een bestaand VNet is deze
workflow niet bedoeld. Runs van deze workflow voor dezelfde resourcegroep en
VNet-naam worden geserialiseerd. Voorkom ook gelijktijdige aanmaak buiten deze
workflow: de controle en het aanmaken zijn geen atomische operatie.
