1. Lettura telemetria (Bypass del Formal Gate per tool di sola lettura):                           
    `You: qual'è la telemetria attuale del veicolo?`                                                   
  - Il planner invoca get_vehicle_telemetry. Il Formal Gate riconosce che è un'azione non-attuatore ed esegue un BYPASS senza errori su AsmetaS, restituendo velocità, corsia e stato dei sensori.                                                                                           

2. Accelerazione con delta numerico:                                                               
    `You: accelera di 10 km/h`                                                                         
  - Il planner pianifica execute_vehicle_action con action='FASTER' e speed_delta=10.  
  - AsmetaS valida l'azione (APPROVED) e la velocità aumenta esattamente di 10 km/h (da 50 a 60 km/h). 

<img width="1684" height="801" alt="immagine" src="https://github.com/user-attachments/assets/085822dd-52be-4e98-b4cb-de957b677ca6" />
