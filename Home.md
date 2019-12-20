# Pasii de proiectare a filtrelor analogice
1. Selecteza tipul aproximarii (Butterworth, Chebysev,, Invers-Chebysev, Cauer)
1. Selecteaza tipul filtrului (trece-jos, trece-sus, trece-banda, opreste banda)
1. Selecteaza implementarea dorita (pasiv - RL, activ - cu biquazi AO-RC / gm-C, activ cu metoda variabilelor de stare)
1. Introducerea specificatiilor
1. Verificarea specificatiilor
1. Calculul k<sub>a</sub> 
1. Calculul k<sub>f</sub> (in functie de tipul filtrului)
* trece jos: k<sub>f</sub> = fstop/fpass
* trece sus: k<sub>f</sub> = fpass/fstop
* trece banda: k<sub>f</sub> = diff(fpass)/diff(fstop)
* opreste-banda k<sub>f</sub> = diff(fstop)/diff(fpass)
7. Calculul ordinului (in functie de tipul de approximare)
* Butterworth : n > log10(Ka)/log10(Kf)
* Chebysev + invers-Chebysev : n > acosh(Ka)/acosh(Kf)
* Cauer : ...
8. Calculul polilor si zerourilor (in functie de tipul de approximare)
8. Calculul functiei de transfer prototip (in functie de implementarea dorita)
8. Denormare / transformare de frecventa (in functie de de approximare)
* Butterworth apass = 3 db?
