<p>The calculation of the weights for each survey use the <a href="https://www.insee.fr/fr/information/2021902">SAS macro CALMAR</a> builded by INSEE. The general principle is to adjust a sample, by reweighting individuals using auxiliary informations available on a number of variables, called calibration variables. The adjustment consists in "setting" the margins of the table crossing all the variables.</p>
<p>The calibration variables used for the calculation of weights are :<br/>
- the nomenclature of territorial units for statistics (ZEAT)<br/>
- the age (AGE)<br/>
- the gender (SEXE)<br/>
- the diploma (DIPL)<br/>
- the nationality (NAT)<br/>
<pre><code>DATA marges;<br/>
INPUT VAR $ N MAR1 MAR2 MAR3 MAR4 MAR5 MAR6 MAR7 MAR8;<br/>
CARDS;<br/>
AGE 6 10.99 16.20 17.50 19.56 17.20 18.55 . .<br/>
SEXE 2 49.02 50.98 . . . . . .<br/>
NAT 3 88.28 5.64 6.08 . . . . .<br/>
DIPL 4 27.83 23.35 33.64 15.18 . . . .<br/>
ZEAT 8 18.86 16.32 6.42 8.62 13.85 11.42 12.17 12.34
;</code></pre>
This list was defined by the statistician at the begin of the ELIPSS project. The method for the calculation of the weights selected is the <i>ranking-ratio</i>.The call of the SAS macro is :<br/>
<pre><code>%CALMAR (DATA=basePond,
POIDS=poids_init,
IDENT=uid,
maxiter=30,
DATAMAR=marges,
PCT=oui,
EFFPOP=&nrep.,
M=2,
EDITPOI=oui,
OBSELI=oui,
DATAPOI=poidsTable,
POIDSFIN=poidsEnq);</code></pre></p>
<p align="center"><a href="https://github.com/alexandremairot/dime_shs_elipss/wiki">Go back</a></p>
