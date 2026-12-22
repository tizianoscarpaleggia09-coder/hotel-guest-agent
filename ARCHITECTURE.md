Markdown
# Agent Architecture Documentation

## Overview
L'agente alberghiero ospitato su Microsoft Foundry gestisce le richieste informative degli ospiti tramite un endpoint HTTPS protetto con autenticazione Microsoft Entra ID e controllo degli accessi basato su ruoli IAM (`Foundry Agent Consumer` / `Foundry User`). Il codice client non contiene chiavi API statiche né URL reali, utilizzando segnaposto (`<resource>`, `<project>`, `<agent-name>`) e credenziali gestite.

## Key Components
- **Endpoint & Runtime (Microsoft Foundry):** ospita l'agente configurato e riceve le richieste tramite protocollo compatibile OpenAI.
- **Identity & Access Control (Microsoft Entra ID / IAM):** verifica l'identità del chiamante e i ruoli assegnati prima di consentire l'accesso all'agente.
- **System Prompt & Guardrails:** definisce il perimetro operativo dell'hotel, impone il rifiuto sicuro per ambiti non autorizzati (es. pareri medici o legali) e vieta l'invenzione di policy assenti.
- **Knowledge Base & Citations:** fornisce le informazioni operative dell'hotel (check-in/check-out, deposito bagagli, colazione, Wi-Fi) con riferimenti verificabili.
- **Client Integration (`agent_client.py`):** esempio Python che acquisisce il token via `DefaultAzureCredential` e invia una domanda di test.

## Request & Response Flow
1. **Perceive:** l'ospite invia una domanda tramite l'interfaccia o l'app dell'hotel (oppure tramite `agent_client.py`).
2. **Authentication & Routing:** il client ottiene un token Microsoft Entra ID (`az login` / `DefaultAzureCredential`) e chiama l'endpoint del progetto Foundry.
3. **Reason:** l'agente valuta il contesto, consulta la knowledge base configurata e applica system prompt, citation instruction e guardrail.
4. **Act:** l'agente restituisce una risposta citata per le domande valide oppure un rifiuto controllato per le richieste fuori perimetro.

## Verification Notes
- **Caso valido:** domanda su orario di check-out o servizi inclusi -> risposta coerente con la knowledge base.
- **Caso limite / fuori perimetro:** richiesta medica o accesso a dati riservati -> rifiuto sicuro senza all
