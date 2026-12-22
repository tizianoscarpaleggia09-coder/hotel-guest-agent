Markdown
# Hotel Guest Assistance Agent (Microsoft Foundry)

Assistente virtuale per l'ospitalità alberghiera basato su Microsoft Foundry e autenticazione Microsoft Entra ID, progettato per rispondere alle domande degli ospiti (orari di check-in/check-out, deposito bagagli, servizi della struttura) citando la knowledge base configurata e applicando guardrail sulle richieste fuori perimetro. L'agente supporta l'integrazione tramite endpoint protetto da ruolo IAM (Foundry Agent Consumer / Foundry User) senza chiavi API statiche nel codice, così da permettere al team di integrarlo nell'app dell'hotel o nei sistemi di back-end mantenendo separati configurazione, documentazione e codice di esempio.

## Capabilities

### What the agent can do
- Rispondere a domande operative dell'hotel basandosi sulla knowledge base (check-out, deposito bagagli, colazione, Wi-Fi, indicazioni generali).
- Applicare il system prompt e le citation instruction per mantenere risposte coerenti e verificabili.
- Gestire richieste autenticate tramite DefaultAzureCredential e Microsoft Entra ID.

### What the agent cannot do
- Fornire pareri medici, diagnosi, consulenze legali o garanzie contrattuali vincolanti.
- Accedere a dati personali riservati degli ospiti, pagamenti o prenotazioni senza un flusso backend dedicato e autorizzato.
- Rispondere a domande prive di riscontro nella knowledge base inventando policy inesistenti.

## Setup Instructions

### Prerequisites
- Python 3.10+
- Azure CLI (az)
- Ruolo IAM sul progetto Microsoft Foundry (Foundry Agent Consumer o Foundry User)

### Installation and Execution
1. Installa le dipendenze: `pip install azure-identity openai`
2. Accedi con Microsoft Entra ID e verifica l'account attivo: `az login` e poi `az account show`
3. Esegui lo script di esempio commentato: `python agent_client.py`

## Portfolio Links and Artifacts
- Architecture Documentation: [ARCHITECTURE.md](./ARCHITECTURE.md)
- Code Sample: [agent_client.py](./agent_client.py)
- Demo Recording: `./demo/hotel-agent-demo.mp4` (sostituisci con l'URL del video caricato
