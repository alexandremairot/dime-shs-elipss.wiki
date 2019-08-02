The regular disseminated file is elaborated from 5 data sets:
* the survey variables
* the background variables
* the census variables
* the weighting variables
* the anonymized id

The background variables are an annual survey where the respondents answered to some questions about their socio-demographics status (legal marital status, highest level of education, household...). The variables joined in the disseminated file are the immediately previous annual survey of the study. Sometimes, the respondents do not answer to the annual survey. In this case, all the variables have the status "no surveyed". But, to optimize the quality, it was decided to impute some "critical" variables and use the values of the most recent answers of the respondents. Just the people who never answer to an annual survey have the status "no surveyed" for these last variables.

The census variables are calculated with the annual survey too. In this survey, the respondents declare where they live. This information is linked with macro economic variables edited by the french national statistic office (INSEE). The variables joined are:
* the code of city of the respondent in the nomenclature of territorial units for statistics level 1 (NUTS1)
* the category of the city of the respondent in the nomenclature of urban area (defined in 2010)
* the kind of the urban area including the city of the respondent (nomenclature defined in 2014)
* the kind of the urban unit including the city of the respondent (nomenclature defined in 2014)

To trace the different sources of the data inside the disseminated file, a prefix is added on all the name of variables. And when the variables is a recoded variables, a suffix is added too. The prefix and the suffix use lowercase letters and the "original" name of the variables, uppercase letters. To separate all the parts of the variable final name, the character "_" is used like separator.
<p align="center"><a href="https://github.com/alexandremairot/dime_shs_elipss/wiki">Go back</a></p>