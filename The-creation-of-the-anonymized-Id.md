<p>The ELIPSS project is based on a panel where all the participants have a unique ID. To disseminated a dataset, it was decided to delete this id to increase the anonymization of the respondants. To define an anonymized ID, it was decided to use the ordered list of the respondant for the survey where it is necessary to create an ID. For each one, we calculed a random value and then, this variable is ordered. The rank of the respondants with the value is the new ID of the interviewed.<br/>
<pre><code>COMPUTE alea_id=RV.CAUCHY(0,1).<br/>
EXECUTE.<br/>
SORT CASES BY alea_id(A).<br/>
COMPUTE UID_ANONYM=$CASENUM.<br/></code></pre>
<p>In the particular case of a survey with multiple wave, the anonymized ID of a respondant is the same for all the waves. To calculate this anonymized ID, we used the files of the anonymized ID of the previous wave and we calculte the new ID for the people who did not answered to one of the all previous waves.</p>