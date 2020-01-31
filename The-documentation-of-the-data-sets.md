The documentation of the data sets is based on the <a href="https://ddialliance.org/Specification/DDI-Codebook/2.5/">DDI-2 standard</a>. The documentation is generated with a R program and spreadsheets for the metadata of the data sets.

For documenting a data sets, it is necessary to create the documentation of each part of the set. For ELIPSS, one set is composed by more than 6 files. The structure of the documentation files need to respect the design of <b>subset-metadata.xlsx</b>. The structure and the columns names have to be not changed. Secondly, it is necessary to create a file to join to link all the documentation files and to describe some general information about the data sets. This "jointure" have to respect the design of <b>joint-metadata.xlsx</b>.

Now, it is possible to generate the documentation with the R function. The functions are in the file named <b>xml-ddic-generator-elipss.R</b>. To be sure to do not change the source code, i encourage the users to use the command <i>source</i> \:
<pre><code>source("xml-ddic-generator-elipss.R")</code></pre>
To generate the documentation, the source code could be \:
<pre><code>inSurvey  &#60;- joinLoad("joint-metadata.xlsx")
if (!(exists("errTable", where=inSurvey))){
  if (exists("inMeta", where =inSurvey)){
    inSurvey$inMeta &#60;- metaFileControl(inSurvey$inMeta)
    if(!(exists("errTable", where=inSurvey$inMeta))){
      inSurvey$inMeta &#60;- ddicProcess(inSurvey$inMeta)
      if(!(exists("errTable",where=inSurvey$inMeta))){
        ddicSurvey &#60;- ddicGenerator(inSurvey,"nesstar")
        ddicSave(inSurvey,ddicSurvey)
      }
    }
  }
}</code></pre>
When the program find some errors in the documentation, it don't generate the XML file. To check the errors, it is possible to use these commands \:
<pre><code>if(exists("errTable", where = inSurvey)){
  inSurvey$errTable
} else {
  if (exists("errTable", where = inSurvey$inMeta)){
    inSurvey$inMeta$errTable
  } 
}</code></pre>

<p align="center"><a href="https://github.com/alexandremairot/dime_shs_elipss/wiki">Go back</a></p>