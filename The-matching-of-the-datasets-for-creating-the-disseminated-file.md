The regular disseminated file is elabored from 5 datasets:
* the survey variables
* the background variables
* the census variables
* the weighting variables
* the anonymized id

The background variables are an annual survey where the respondants answered to some questions about their socio-demographics status (legal marital status, highest level of education, household...). The variables joined in the disseminated file are the immediately previous annual survey of the study. Sometimes, the respondants do not answer to the annual survey. In this case, all the variables have the status "no surveyed". But, to optimazed the quality, it was decided to impute some "critical" variables and use the values of the most recent answered of the intervieweds. Just the people who never answer to an annual survey have the status "no surveyed" for the "critical" background variables.

The census variables are calculed with the annual survey too. In this survey, the respondants declare where they live. This information is linked with macro economic variables edited by the french national statistic office (INSEE). 