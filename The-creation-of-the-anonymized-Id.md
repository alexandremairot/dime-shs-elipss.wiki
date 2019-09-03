<p>The ELIPSS project is based on a panel where all the participants have a unique ID. To disseminated a data set, it was decided to delete this id to increase the anonymization of the respondents. To define an anonymized ID, it was decided to use the ordered list of the respondent for the survey where it is necessary to create an ID. For each one, we calculated a random value and then, this variable is ordered. The rank of the respondents with the value is the new ID of the interviewed.<br/>
<pre><code>COMPUTE alea_id=RV.CAUCHY(0,1).<br/>
EXECUTE.<br/>
SORT CASES BY alea_id(A).<br/>
COMPUTE UID_ANONYM=$CASENUM.<br/>
EXECUTE.<br/></code></pre>
<p>In the particular case of a survey with multiple waves, the anonymized ID of a respondent is the same for all the waves. To calculate this ID for a new wave, we used the files of the anonymized ID of the previous waves and we calculate a ID just for the people who never answered to one wave.</p>
<p align="center"><a href="https://github.com/alexandremairot/dime_shs_elipss/wiki">Go back</a></p>