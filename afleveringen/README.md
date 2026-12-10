# Afleveringen

`afleveringen.py` bevat de vragen van *Aflevering spelen* en controleert ze:

- de beginletters (bij personen van de achternaam) vormen precies het 12-letterwoord;
- de zoektip gebruikt alleen zoekwoorden die ook in de vraag staan (Latijnse namen uit de vraag mogen dus);
- de volgorde is gehusseld: geen twee opeenvolgende vragen geven letters die in het woord in dezelfde volgorde naast elkaar staan, vraag 1 begint niet met de eerste letter van het woord, de puzzel staat tussen vraag 4 en 9 en vraag 12 is de muziekvraag;
- het antwoord, of een groot deel ervan, staat niet in de vraag, niet in de zoektip en niet in een andere vraag van dezelfde aflevering.

De afleveringen met `s=1` zijn *samengesteld*: echte vragen uit de uitzendingen (S25-S26), met de tekst zoals de presentator hem voorlas (licht opgeschoond), opnieuw gecombineerd tot nieuwe 12-letterwoorden. Elke vraag komt één keer voor; de x-regel noemt de uitzenddatum.

Afleveringen met een titel `t` (zoals *Eigen huis in puin special*) zijn *eigen afleveringen*: een eigen thema, een vaste volgorde (`vast=1`, wel gecontroleerd op husselen), zonder puzzel of muziekvraag. Een vraag kan een plaatje hebben (`img`, bijvoorbeeld `img/torxkop.svg`).

`python3 afleveringen.py` schrijft `afleveringen.json`; die inhoud staat in `index.html` in het blok `aflData`.
