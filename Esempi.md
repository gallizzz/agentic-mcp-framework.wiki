# Esempi e Scenari di Test

Questa sezione raccoglie le dimostrazioni pratiche e gli scenari di test del framework con diversi server di ambiente e modelli formali:

---

## Scenari Attivi

### 1. [Scenario Veicolo: Guida Autonoma e Safety Enforcer](Esempi-‐-Veicolo)
Lo scenario principale del framework: un veicolo con controllo di velocità e corsia supervisionato dalla regola ASM *Keep Right* via AsmetaS:
- Inizializzazione: discovery dei server MCP, verifica del modello su AsmetaS e avvio della sessione formale.
- Interrogazione telemetrica con Bypass del gate (tool annotato `readOnlyHint`).
- Accelerazione scalata con delta numerico (`speed_delta`).
- Intervento di **Formal Shielding** con correzione automatica di manovre non sicure.
- Analisi formale delle decisioni del modello ASM.

### 2. [Scenario Pillbox: riprogrammazione delle dosi con preview](Esempi-‐-Pillbox)
Il caso di studio in modalità `submit`: un portapillole simulato, con lo scheduler ASM come enforcer e la verifica del piano su un gemello isolato:
- Corrispondenza tra i prompt in chat e gli scenari.
- Tracce degli scenari M1 e M2-A/B/C.
- Casi aggiuntivi di richiesta singola con finestra ampia.

---

## Scenari di Sviluppo Precedenti

- **Pet Store API (Legacy Mock)**:
  Primo test di wrapping REST via FastMCP per validare la connessione MCP su strumenti CRUD esterni.

<img width="944" height="1016" alt="Petstore Legacy Mock" src="https://github.com/user-attachments/assets/7c1d2b59-b864-4328-b83b-81dd4129a4e2" />