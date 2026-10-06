1. Inizializzazione dell'agente:
<img width="1392" height="200" alt="immagine" src="https://github.com/user-attachments/assets/a33cd650-1dc5-4a7e-b012-4852060813b8" />

2. Interazione con l'agente:
<img width="1860" height="700" alt="immagine" src="https://github.com/user-attachments/assets/ff086688-c118-419d-989f-ed13d2910a3c" />

3. Comportamento inaspettato:
<img width="1857" height="262" alt="immagine" src="https://github.com/user-attachments/assets/3cdd5fe5-0145-4ef1-90dc-7e736ecf9225" />

Perché questo specifico modello ASM di esempio  
  specifica solo l'obbligo di occupare la corsia di destra se libera ("Keep right rule"), e
  non include una regola esplicita di prevenzione collisioni (es. "se la corsia non è libera,
  vieta di andare a destra").

  Per vietare lo spostamento a destra quando la corsia è occupata, il modello ASM avrebbe
  dovuto avere una guardia aggiuntiva, ad esempio:

    if (not rightLaneFree and inputAction = LANE_RIGHT) then
        outAction := IDLE // oppure outAction := STOP

  Ma per la specifica formale attualmente presente nel file SafetyEnforcerModel.asm, la regola
  è stata soddisfatta