# STATUS: Ten Overstaan

*Bijgewerkt 29-11-2026. Lees dit eerst bij een nieuwe sessie, daarna `docs/ontwerp.md` (vooral "Versie 0.2" en "Bijsturing na stijlproef 1").*

## Waar we staan
- **v0.1 (index.html)**: speelbare proof of concept, 5 dagen, 4 verhaallijnen, 5 eindes. Live: https://jarno-cremer.github.io/ten-overstaan/. Jarno: "leuke poc", maar UI simplistisch, verhaallijnen voorspelbaar, te zwaar gestraft aan het einde.
- **Stijlproef 1 (proef.html)**: fysiek bureau met loket, slepen, rode draden, stempels. Jarno: graphics goed genoeg, maar **lijkt te veel op Papers, Please** en de poppetjes moeten beter. Wordt vervangen; niet verder polijsten.
- **Figuren**: opgelost met `tools/gen_portraits.py` (SDXL gouache, expressies via gezichts-inpainting, in de ComfyUI-venv, via gpuq-reservering). Test 2 in `assets/portraits/test2/` (niet in git): Ronnie, Tine, Henk en De Vries, neutraal/nerveus/boos. **Jarno: "helemaal mooi"**, dus deze stijl is gekozen.

## Werkafspraken met Jarno
- Stap voor stap: na elke stap laten zien, dan pas verder.
- Verhaal is het belangrijkste. Identiteit: tussen kantoorleven en dossieronderzoek, gameplay (bellen, archief, tijdlijn) wordt in het verhaal opgebouwd.
- Straffen: geleidelijk, niet herstelbaar, iets zachter.
- Verhaallijnen: verweven en grijze dilemma's.

## Volgende stappen
1. **Stijlproef 2** (`proef2.html`): één cliënt (valse De Vries) in je eigen kantoor aan het bureau, geschilderd portret dat van expressie wisselt tijdens het gesprek, onderzoek via telefoon (Grondboek bellen) en dossierschrift (markeren/aantekeningen in plaats van rode draden), beslissen met vulpen (passeren) of dossiermap dicht (weigeren), melden 's avonds via LOT-portaal op de laptop. Lessen uit de evaluatie van stijlproef 1: inspecteren mag slepen niet blokkeren, geen onomkeerbare actie bij één verkeerde sleep, notitieblok groeit mee of scrollt, geen toetsen vóór de start.
2. Portretten verbeteren vóór de nachtjob: 3 seeds per figuur en de beste kiezen (Ronnie werd te cartoonesk en kreeg een snor), lagere inpaint-sterkte (Henk kreeg een baard bij "boos"). Nachtjob voor alle ~20 figuren pas als de verhaallijnen vastliggen (~2 min per beeld gemeten terwijl er een futsal-job naast draaide).
3. Daarna: straffen herzien, dan verhaallijnen herschrijven.

## Checks
- `node tests/run.mjs` (data + eindes v0.1), `python tests/e2e.py <einde> <map>` (UI v0.1), `python tests/proef_e2e.py <map>` (stijlproef 1). Lokale server: `python -m http.server 8765`.
- Evaluator-subagent vóór je iets aan Jarno laat zien.
