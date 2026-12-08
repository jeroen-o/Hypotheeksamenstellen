# Hypotheek Samenstellen

Adviseurswerkblad voor hypotheekadvies als één standalone HTML-bestand (`index.html`): geen build-step, geen externe API's of CDN's.

## Onderdelen
**Inventarisatie:** themaoverzicht, klantgegevens, inkomen (loondienst, onderneming, uitkering, pensioen, overig), vermogen, verplichtingen (toetslast per type), woonsituatie (huur/koop, overwaarde/EWR).

**Hypotheekadvies:** doelstelling, onderpand (OVB, startersvrijstelling, energielabel), financiering (kosten, NHG, overbrugging, eigen middelen, LTV), samenstellen (meerdere opzetten, leningdelen annuïteit/lineair/aflossingsvrij, rentevast + rente na RVP, extra aflossingen, bruto/netto, aflosverloop + grafieken), maximale hypotheek (woonquote, peildata, gevoeligheid toetsrente), kijk & vergelijk, motiveren (concepttekst), rapport (print via `window.open`), aanvraag & notaris-checklist.

## Opslag
Gegevens staan alleen in het geheugen (geen localStorage, geschikt voor Google Sites-embed). Gebruik **Exporteren/Importeren** (JSON) om een dossier te bewaren.

## Parameters (2026, verifiëren)
Huisstijl: kleuren en lettertype (Open Sans) afgeleid van de stylesheet van hypotheekbond.nl — primair #1c4a73, actie #3987cd.

Aftrektarief 37,56%, eigenwoningforfait 0,35%, Hillen-afbouw, NHG-provisie 0,4%, NHG-grens € 470.000 / € 498.200, startersgrens OVB € 555.000, toetsrente min. 5% bij rentevast < 10 jaar. Woonquotetabellen zijn overgenomen uit de bronapplicatie. Alle uitkomsten zijn indicatief.
