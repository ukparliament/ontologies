# Enhanced affirmatives under the Investigatory Powers Act 2016

Instruments can be laid under an enhanced affirmative procedure under [section 268 of the Investigatory Powers Act 2016](https://www.legislation.gov.uk/ukpga/2016/25/section/268). While the instrument is laid as a draft instrument, it is a slightly different procedure to a normal draft affirmative. The instrument is subject to a 40-day pre-approval period meaning that the instrument must sit before Parliament for 40 days before the Houses can approve. In the first 30 days of the period, either House of Parliament can resolve or a committee of either House can recommend that subsections 6-9 of 268 should apply. Subsections 6-9 extends the 40-day clock period to a 60-day period. 

There have been two instruments laid under the procedure since 2016. 

## All enhanced affirmatives under the Investigatory Powers Act 2016
* [All enhanced affirmatives under the Investigatory Powers Act 2016](https://shorter.matdata.eu/7v)

## Enhanced affirmatives under Investigatory Powers Act 2016 currently before Parliament

* [Enhanced affirmatives under Investigatory Powers Act 2016 currently before Parliament](https://shorter.matdata.eu/7w)
  
## Enhanced affirmatives under Investigatory Powers Act 2016 by session

* [2026-](https://shorter.matdata.eu/7x)

* [2024-26](https://shorter.matdata.eu/7y)
  
* [2023-24](https://shorter.matdata.eu/7z)
  
* [2022-23](https://shorter.matdata.eu/80)
  
* [2021-22](https://shorter.matdata.eu/81)
  
* [2019-21](https://shorter.matdata.eu/82)
  
* [2019](https://shorter.matdata.eu/83)
  
* [2017-19](https://shorter.matdata.eu/84)
  
## Filtering by time period
If you have a specified time period you're interested in then you can amend the query above by adding either of the following strings in the Sparql query:

FILTER ( str(?LaidDate) > '2017-06-01' && str(?LaidDate) < '2019-10-09') 

Or if you want to only see instruments before/after a certain point use the following (just remember to change the less-than/greater-than sign depending on your need for before/after):

FILTER ( str(?itemDate) > '2019-12-13')

## Secondary Legislation Scrutiny Committee (SLSC) consideration

Section 268 of the 2016 Act provides for an “enhanced affirmative procedure” whereby an instrument laid under the Act must be laid before Parliament in draft, along with an explanatory document, for 40 days before it can be approved by resolution of each House. Within 30 days of laying, either House may pass a resolution in respect of the instrument or a committee charged with reporting on the regulations may make a recommendation about the instrument, in which case an enhanced procedure under section 268(6) to (9) of the 2016 Act applies. The enhanced procedure requires the Secretary of State to have regard to any representations, any resolution of either House and any recommendations of a relevant committee made within a 60–day period after laying. If, at the end of that period, the regulations are approved by each House, the Secretary of State may make them

The [Secondary Legislation Scrutiny Committee (SLSC)](https://committees.parliament.uk/committee/255/secondary-legislation-scrutiny-committee/) is responsible for considering enhanced affirmatives under the Investigatory Powers Act 2016. There is no allocated committee in the House of Commons, in theory any committee may decide to pick up the instrument for consideration but this has not occurred to any instrument that's been laid under the procedure, as of June 2024. 

* [Recommendations by the SLSC](https://shorter.matdata.eu/85)

## Enhanced affirmatives under IPA16 motions tabled
The Government must table a motion to approve an affirmative instrument if the instrument is to be debated. An instrument cannot be debated without this motion being tabled.

* [Approval motions tabled in the House of Commons](https://shorter.matdata.eu/86)

* [Approval motions tabled in the House of Lords](https://shorter.matdata.eu/87)

    * [Amendments to the approval motion tabled in the House of Lords](https://shorter.matdata.eu/88)   

* [Motions that subsections 6-9 of section 268 of the Investigatory Powers Act 2016 in the House of Commons](https://shorter.matdata.eu/89)

* [Motions that subsections 6-9 of section 268 of the Investigatory Powers Act 2016 in the House of Lords](https://shorter.matdata.eu/8a)
  
## Questions on motions and outcomes
Many of the motions above will be debated and a question asked at the end of debate on whether the motion should be approved. We are unable to provide a query that shows specific motions and their outcomes, this is because a workpackage might have multiple motions tabled against it but only one motion might get debated and a question asked. At the moment we’re unable to show which motion the question applies to so the sparql query cannot provide a true picture. For that reason the following queries show questions asked and their outcomes.

* [Questions on motion to approve the instrument (House of Commons)](https://shorter.matdata.eu/8b)

* [Questions on motion to approve the instrument (House of Lords)](https://shorter.matdata.eu/8c)

    * [Questions on amendments to the approval motion (House of Lords)](https://shorter.matdata.eu/8d)

* [Questions on motions that subsections 6-9 of section 268 of the Investigatory Powers Act 2016 in the House of Commons](https://shorter.matdata.eu/8e)

* [Questions on motions that subsections 6-9 of section 268 of the Investigatory Powers Act 2016 in the House of Lords](https://shorter.matdata.eu/8f)
  

## Enhanced affirmatives under IPA16 debated
All enhanced affirmatives under IPA16, unless withdrawn, will be debated in the House of Commons and the House of Lords.

* [Debated in both Houses](https://matgui.matdata.eu/#query=%23%20This%20query%20uses%20classes%20from%20UK%20Parliament's%20procedure%20ontology%3A%0A%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fprocedure-ontology.html.%0A%0A%23%20All%20affirmative%20instruments%2C%20unless%20withdrawn%20or%20lapsed%2C%20will%20be%20debated%20in%20the%20House%20of%20Commons%20and%2C%20if%20laid%2C%20in%20the%20House%20of%20Lords.%20This%20query%20looks%20for%20affirmative%20instruments%20laid%20before%20the%20House%20of%20Commons%20AND%20the%20House%20of%20Lords.%20The%20query%20does%20limit%20the%20results%20to%20instruments%20that%20have%20not%20been%20withdrawn%20and%20will%20also%20include%20instruments%20not%20yet%20debated%20in%20one%20House%20or%20both%20Houses%20yet.%0A%0APREFIX%20%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2Fschema%2F%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX%20id%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2F%3E%0A%0A%23%20The%20above%20rows%20describe%20where%20the%20datasets%20that%20this%20query%20is%20built%20on%20come%20from.%0ASELECT%20DISTINCT%20%3FSI%20%3FSIname%20%3FlaidDate%20%3FlayingBodyName%20%3Fproc%20%3FprocName%20%3FworkPackage%20%3FCommonsDebate%20%3Fdate%20%3FLordsDebate%20%3Fdate3%0AWHERE%20%7B%0A%20%20%23%20The%20select%20row%20is%20identifying%20what%20information%20to%20return%20from%20the%20query.%20These%20are%20all%20variables%20from%20the%20query%20below.%0A%0A%20%20%23%20SPARQL%20variables%20start%20with%20a%20%3F%20and%20can%20match%20any%20node%20(resource%20or%20literal)%20in%20the%20RDF%20dataset.%0A%0A%20%20%3FSI%20a%20%3AStatutoryInstrumentPaper%20.%0A%0A%20%20%23%20An%20SI%20is%20considered%20a%20workpackageable%20thing%20which%20is%20the%20focus%20of%20a%20workpackage%0A%0A%20%20%3FSI%20rdfs%3Alabel%20%3FSIname%20%3B%0A%20%20%20%20%20%20%3AlaidThingHasLaying%2F%3AlayingHasLayingBody%2F%3Aname%20%3FlayingBodyName%20.%0A%0A%20%20%3FSI%20%3AlaidThingHasLaying%2F%3AlayingDate%20%3FlaidDate%20.%0A%0A%20%20%3FSI%20%3AworkPackagedThingHasWorkPackage%20%3FworkPackage%20.%0A%0A%20%20%23%20A%20workpackage%20is%20a%20group%20of%20business%20items%20under%20a%20procedure%20or%20as%20determined%20by%20a%20committee%2C%20for%20example%3A%20business%20items%20considered%20during%20the%20passage%20of%20a%20particular%20Statutory%20Instrument.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasProcedure%20%3Fproc%20.%0A%0A%20%20FILTER%20(%3Fproc%20IN%20(id%3AdWV8Yjj6))%0A%0A%20%20%3Fproc%20%3Aname%20%3FprocName%20.%0A%0A%20%20%23%20Statutory%20instruments%20can%20be%20laid%20under%20a%20number%20of%20procedures%20with%20all%20having%20different%20routes%20through%20Parliament.%20This%20filter%20limits%20the%20results%20to%20look%20for%20instruments%20that%20have%20been%20laid%20under%20one%20of%20the%20affirmative%20procedures%2C%20such%20instruments%20must%20be%20debated%20and%20approved%20by%20the%20House%20unless%20the%20instrument%20has%20been%20withdrawn%20or%20lapses.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3FLordsLaid%20.%0A%0A%20%20%3FLordsLaid%20%3AbusinessItemHasProcedureStep%20id%3ApuVMaN7t%20.%0A%0A%20%20%23%20A%20business%20item%20is%20an%20item%20of%20business%20conducted%20either%20within%20or%20outside%20Parliament.%20For%20example%3A%20the%20tabling%20of%20an%20early%20day%20motion%2C%20a%20laying%20of%20a%20paper%2C%20the%20making%20of%20a%20statutory%20instrument%20by%20a%20government%20minister.%20This%20filter%20limits%20the%20results%20to%20instruments%20laid%20before%20both%20Houses%20using%20the%20step%20id%20for%20the%20'Laid%20before%20the%20House%20of%20Lords'%20step.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi%20.%0A%0A%20%20%20%20%3Fbi%20%3AbusinessItemHasProcedureStep%20%3FDebateId%20%3B%0A%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate%20.%0A%0A%20%20%20%20%3FDebateId%20%3AprocedureStepName%20%3FCommonsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId%20IN%20(id%3AADYK7qyp%2C%20id%3AFLHAXypO%2C%20id%3AiP8sYvs3))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%20House%20of%20Commons%2C%20the%20two%20step%20ids%20are%20for%20the%20Commons%20debate%20steps%20-%20Chamber%20debate%20or%20Delegated%20Legislation%20Committee%20debate.%20Instruments%20can%20only%20be%20debated%20in%20the%20House%20of%20Commons%20once.%20We've%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%20that%20have%20been%20debated%20in%20the%20Lords%20but%20not%20the%20Commons.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi3%20.%0A%0A%20%20%20%20%3Fbi3%20%3AbusinessItemHasProcedureStep%20%3FDebateId2%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate3%20.%0A%0A%20%20%20%20%3FDebateId2%20%3AprocedureStepName%20%3FLordsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId2%20IN%20(id%3AvOCSRhjw%2C%20id%3At6rhEBNk%2C%20id%3AB2LaetF9%2C%20id%3AB2LaetF9))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%20House%20of%20Lords%2C%20the%20two%20step%20ids%20are%20for%20the%20Lords%20debate%20steps%20-%20Chamber%20debate%20or%20Grand%20Committee%20debate.%20Instruments%20can%20be%20debated%20in%20the%20House%20of%20Lords%20twice%2C%20once%20in%20Grand%20Committee%20and%20then%20later%20in%20the%20main%20Chamber%20so%20instruments%20may%20appear%20more%20than%20once%20in%20the%20results.%20We've%20also%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%20that%20have%20been%20debated%20in%20the%20Commons%20but%20not%20the%20Lords.%0A%0A%20%20MINUS%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi5%20.%0A%0A%20%20%20%20%3Fbi5%20%3AbusinessItemHasProcedureStep%20%3FwithdrawnId%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate5%20.%0A%0A%20%20%20%20%3FwithdrawnId%20%3AprocedureStepName%20%3Fwithdrawn%20.%0A%0A%20%20%20%20FILTER%20(%3FwithdrawnId%20IN%20(id%3ALkpqQD8q%2C%20id%3AVQx4bcZV))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20for%20negation%2C%20we're%20limiting%20the%20results%20to%20not%20show%20instruments%20withdrawn%20from%20the%20House.%20The%20reason%20for%20this%20is%20because%20the%20results%20would%20be%20come%20diluted%20with%20instruments%20that%20have%20not%20and%20will%20never%20be%20debated%20and%20there%20are%20rather%20a%20lot%20of%20them.%20For%20more%20information%20on%20these%20instruments%20please%20see%20the%20withdrawn%20query%3A%0A%20%20%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fmeta%2Fqueries%2Finstrument-types%2Fstatutory-instruments%2F%23withdrawn-statutory-instruments%0A%7D&endpoint=https%3A%2F%2Fapi.parliament.uk%2Fsparql&requestMethod=POST&tabTitle=Query%202&headers=%7B%7D&contentTypeConstruct=text%2Fturtle%2C*%2F*%3Bq%3D0.9&contentTypeSelect=application%2Fsparql-results%2Bjson%2C*%2F*%3Bq%3D0.9&outputFormat=Table)
  

