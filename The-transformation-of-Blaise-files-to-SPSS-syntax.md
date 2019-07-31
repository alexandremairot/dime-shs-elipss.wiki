<p>The transformation of Blaise file to SPSS syntax use the program <b>BLAISE CAMELEON</b>.</p><p>However, two languages need to be declared in the BLAISE files: <b>FRA</b> and <b>META_1</b>. The <i>FRA language</i> contain the literal question and the <i>META_1</i> the label of the variable.<br/>
<pre><code>LANGUAGES = <br/>
fra "Question",<br/>
meta_1 "Label"</code></pre></p>
<p>Moreover, all the missing values have to be declared in the items library. The model of them use the rules defined by the <a href="https://www.europeansocialsurvey.org/">ESS ERIC</a>. It is impossible to use the regular <i>DK</i>, <i>RF</i> and <i>EMPTY</i> existing in the BLAISE environment. One part of the 2nd step of the curation is to recode these missing values. We defined 6 kind of missing values/items. All are not used for all the variables but their definitions are always the same. One example of items library with all the kind of missing values (<i>No applicable</i> to <i>No surveyed</i>) :<br/>
<pre><code>TYPE<br/>
yesNo = (<br/>
it1 (1) "Yes" "Yes",<br/>
it2 (2) "No" "No",<br/>
nc (6) "" "Not applicable", {specific missing value}<br/>
rr (7) "" "Refuse", {RF recoded}<br/>
nsp (8) "" "Don't know", {DK recoded}<br/>
npr (9) "" "No answer", {EMPTY recoded}<br/>
xvm (99) "" "Missing value", {specific missing value}<br/>
ne (996) "" "Not surveyed" {specific missing value}<br/>
)</pre></code></p>
<p>And the last specification is the structure of the csv dataset form BLAISE.When the data are exported by <b>BLAISE MANIPULA</b>, it is necessary to use the next options :<br/>
<pre><code>SETTINGS<br/>
SEPARATOR = '|'<br/>
HEADERLINE = YES <br/>
CHARACTERSET = ANSI </pre></code></p>
<p align="center"><a href="https://github.com/alexandremairot/dime_shs_elipss/wiki">Go back</a></p>
