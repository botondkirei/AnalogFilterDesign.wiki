# Introducerea specificatiilor
1. Selectewza tipul aproximarii (Butterworth, Chebysev,, Invers-Chebysev, Cauer)
2. Selecteaza tipul filtrului (trece-jos, trece-sus, trece-banda, opreste banda)
3. Introducerea specificatiilor
4. Verificarea specificatiilor
5. Calculul Ka
6. Calculul Kf (in functie de tipul filtrului)
6.a. trece jos: kf = fstop/fpass
6.b. trece sus: kf = fpass/fstop
6.c. trece banda: kf = diff(fpass)/diff(fstop)
6.d. opreste-banda kf = diff(fstop)/diff(fpass)
7. Calculul ordinului (in functie de tipul de approximare)
8. Calculul polilor si zerourilor (in functie de tipul de approximare)
9. Denormare / transformare de frecventa (in functie de tipul filtrului)

