# Remedial Orders

Remedial orders are made by a minister under the [Human Rights Act 1998](https://www.legislation.gov.uk/ukpga/1998/42/schedule/2) to amend legislation which has been found incompatible with the European Convention on Human Rights. Remedial orders can be used to amend both primary and secondary legislation, and they may do anything necessary to fix the incompatibility with the Convention rights. 

A minister formally presents a proposal for a draft remedial order which Parliament, including the Joint Committee on Human Rights, has 60 days to scrutinise. At the end of the period, the minister can lay a draft remedial order. In some more urgent cases, the minister may lay a made remedial order. 

More information on the procedure can be found [here](https://guidetoprocedure.parliament.uk/articles/Htt2atZR/remedial-orders).

## All proposed draft remedial orders and remedial orders laid before Parliament

* [All proposed draft remedial orders and remedial orders](https://shorter.matdata.eu/ao)
    * [Proposed draft remedial orders](https://shorter.matdata.eu/ap)
    * [Draft affirmative remedial orders](https://shorter.matdata.eu/aq)
	* [Made affirmative remedial orders](https://shorter.matdata.eu/ar) (As of March 2022 there have been no made affirmative remedial orders)


## Proposed draft remedial orders and remedial orders currently before Parliament

The following query will show all proposed draft remedial orders and remedial orders currently before Parliament. 

* [All proposed draft remedial orders and remedial orders before Parliament](https://shorter.matdata.eu/as) 
    * [Proposed draft remedial orders](https://shorter.matdata.eu/at)
    * [Draft affirmative remedial orders](https://shorter.matdata.eu/au)
	* [Made affirmative remedial orders](https://shorter.matdata.eu/av)

## Proposed draft remedial orders and remedial orders by session

* <a href="https://shorter.matdata.eu/aw">2026-</a>

* <a href="https://shorter.matdata.eu/ax">2024-26</a>

* <a href="https://shorter.matdata.eu/ay">2023-24</a>

* <a href="https://shorter.matdata.eu/az">2022-23</a>

* <a href="https://shorter.matdata.eu/b0">2021-22</a>

* <a href="https://shorter.matdata.eu/b1">2019-21</a>

* <a href="https://shorter.matdata.eu/b2">2019</a>

* <a href="https://shorter.matdata.eu/b3">2017-19</a> 

## Filtering by time period

If you have a specified time period you're interested in then you can amend the query above by adding either of the following strings in the Sparql query:

    FILTER ( str(?LaidDate) > '2017-06-01' && str(?LaidDate) < '2019-10-09') 

Or if you want to only see proposed negative statutory instruments before/after a certain point use the following (just remember to change the less-than/greater-than sign depending on your need for before/after):

    FILTER ( str(?itemDate) > '2019-12-13')
	
## Remedial Orders and their preceding proposed draft remedial orders

Once a proposed draft remedial order has been before Parliament for 60 days then Government can then lay a following Statutory Instrument. The following query shows all instruments that were preceded by a proposed draft remedial order. Generally it will most likely be a draft affirmative remedial order that will have such a relationship but occasionally the Government may lay a made affirmative remedial order if the Joint Committee on Human Rights has recommended such action when considering the proposed draft remedial order.

* [Remedial orders with preceding proposed draft remedial orders](https://shorter.matdata.eu/b4)

## Government statements 

When a proposed draft remedial order is laid before Parliament it can occasionally be accompanied by a written statement, as can draft affirmative remedial orders. There may also be statements from Government setting out the representations made on a remedial order. 

* [All statements](https://shorter.matdata.eu/b5)

## Joint Committee on Human Rights (JCHR) 

### Correspondence published by the Joint Committee on Human Rights (JCHR)

Correspondence relating to a proposed draft remedial order and remedial orders may be published by the JCHR at the point of laying in Parliament through to after the procedure has concluded.

* [Correspondence published by the Joint Committee on Human Rights (JCHR)](https://shorter.matdata.eu/b6)
  
### Joint Committee on Human Rights (JCHR) inquiries and calls for evidence

As part of the Joint Committee on Human Rights scrutiny of proposed remedial orders and remedial orders they may decide to open an inquiry into the instruments as well as call for evidence. Inquiries may be opened at any time during an instrument's time before Parliament. Calls for evidence are usually made when an inquiry is opened but they can happen independently. Evidences will be sought from a wide range of groups and individuals with relevant experience and interest. 

* [Inquiries opened](https://shorter.matdata.eu/b7)

* [Call for evidence](https://shorter.matdata.eu/b8)

### Joint Committee on Human Rights (JCHR) consideration

All proposed draft remedial orders and remedial orders will be considered by the Joint Committee on Human Rights (JCHR). For proposed draft remedial orders the Committee considers whether the procedure is appropriate, the content is appropriate or if primary legislation is more appropriate. For the remedial orders the Committee considers whether the House(s) should approve the order. The following queries break down committee consideration:

* [All paper types](https://shorter.matdata.eu/b9)

* [Proposed draft remedial orders](https://shorter.matdata.eu/ba)

* [Affirmative remedial orders](https://shorter.matdata.eu/bb)

#### Government responses to Joint Committee on Human Rights (JCHR) reports

The Government can respond to reports by the Joint Committee on Human Rights (JCHR) in the form of a paper laid before the House(s) or for proposed draft remedial orders as part of the following order's explanatory memorandum. 

* [Government responses to the decisions made by the Joint Committee on Human Rights](https://shorter.matdata.eu/bc)


## Remedial orders motions

The Government must table a motion to approve an affirmative instrument if the instrument is to be debated. 

### Questions on motions and outcomes

Many of the motions above will be debated and a question asked at the end of debate on whether the motion should be approved. We are unable to provide a query that shows specific motions and their outcomes, this is because a workpackage might have multiple motions tabled against it but only one motion might get debated and a question asked. At the moment we’re unable to show which motion the question applies to so the sparql query cannot provide a true picture. For that reason the following queries show questions asked and their outcomes.

* [Questions on motion to approve the instrument (House of Commons)](https://shorter.matdata.eu/bd)

* [Questions on motion to approve the instrument (House of Lords)](https://shorter.matdata.eu/be)

### Lapsed motions 

Any motions that have yet to have an outcome (agreed, disagreed or withdrawn) at the end of session will lapse. At the beginning of the new session the Government or Members can table motion again.

* [All motions lapsed at the end of all sessions](https://shorter.matdata.eu/bf)

## Remedial orders debated 

All affirmative remedial orders, unless withdrawn, revoked or lapsed, will be debated in the House of Commons and the House of Lords.

* [Debated in both Houses](https://matgui.matdata.eu/#query=%23%20This%20query%20uses%20classes%20from%20UK%20Parliament's%20procedure%20ontology%3A%0A%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fprocedure-ontology.html.%0A%0A%23%20All%20affirmative%20instruments%2C%20unless%20withdrawn%20or%20lapsed%2C%20will%20be%20debated%20in%20the%20House%20of%20Commons%20and%2C%20if%20laid%2C%20in%20the%20House%20of%20Lords.%20This%20query%20looks%20for%20affirmative%20instruments%20laid%20before%20the%20House%20of%20Commons%20AND%20the%20House%20of%20Lords.%20The%20query%20does%20limit%20the%20results%20to%20instruments%20that%20have%20not%20been%20withdrawn%20and%20will%20also%20include%20instruments%20not%20yet%20debated%20in%20one%20House%20or%20both%20Houses%20yet.%0A%0APREFIX%20%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2Fschema%2F%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX%20id%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2F%3E%0A%0A%23%20The%20above%20rows%20describe%20where%20the%20datasets%20that%20this%20query%20is%20built%20on%20come%20from.%0ASELECT%20DISTINCT%20%3FSI%20%3FSIname%20%3FlaidDate%20%3FlayingBodyName%20%3Fproc%20%3FprocName%20%3FworkPackage%20%3FCommonsDebate%20%3Fdate%20%3FLordsDebate%20%3Fdate3%0AWHERE%20%7B%0A%20%20%23%20The%20select%20row%20is%20identifying%20what%20information%20to%20return%20from%20the%20query.%20These%20are%20all%20variables%20from%20the%20query%20below.%0A%0A%20%20%23%20SPARQL%20variables%20start%20with%20a%20%3F%20and%20can%20match%20any%20node%20(resource%20or%20literal)%20in%20the%20RDF%20dataset.%0A%0A%20%20%3FSI%20a%20%3AStatutoryInstrumentPaper%20.%0A%0A%20%20%23%20An%20SI%20is%20considered%20a%20workpackageable%20thing%20which%20is%20the%20focus%20of%20a%20workpackage.%0A%0A%20%20%3FSI%20rdfs%3Alabel%20%3FSIname%20%3B%0A%20%20%20%20%20%20%3AlaidThingHasLaying%2F%3AlayingHasLayingBody%2F%3Aname%20%3FlayingBodyName%20.%0A%0A%20%20%3FSI%20%3AlaidThingHasLaying%2F%3AlayingDate%20%3FlaidDate%20.%0A%0A%20%20%3FSI%20%3AworkPackagedThingHasWorkPackage%20%3FworkPackage%20.%0A%0A%20%20%23%20A%20workpackage%20is%20a%20group%20of%20business%20items%20under%20a%20procedure%20or%20as%20determined%20by%20a%20committee%2C%20for%20example%3A%20business%20items%20considered%20during%20the%20passage%20of%20a%20particular%20Statutory%20Instrument.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasProcedure%20%3Fproc%20.%0A%0A%20%20FILTER%20(%3Fproc%20IN%20(id%3A1HAWKzS2%2C%20id%3AiAISgq1R))%0A%0A%20%20%3Fproc%20%3Aname%20%3FprocName%20.%0A%0A%20%20%23%20Statutory%20instruments%20can%20be%20laid%20under%20a%20number%20of%20procedures%20with%20all%20having%20different%20routes%20through%20Parliament.%20This%20filter%20limits%20the%20results%20to%20look%20for%20instruments%20that%20have%20been%20laid%20under%20one%20of%20the%20affirmative%20procedures%2C%20such%20instruments%20must%20be%20debated%20and%20approved%20by%20the%20House%20unless%20the%20instrument%20has%20been%20withdrawn%20or%20lapses.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3FLordsLaid%20.%0A%0A%20%20%3FLordsLaid%20%3AbusinessItemHasProcedureStep%20id%3ApuVMaN7t%20.%0A%0A%20%20%23%20A%20business%20item%20is%20an%20item%20of%20business%20conducted%20either%20within%20or%20outside%20Parliament.%20For%20example%3A%20the%20tabling%20of%20an%20early%20day%20motion%2C%20a%20laying%20of%20a%20paper%2C%20the%20making%20of%20a%20statutory%20instrument%20by%20a%20government%20minister.%20This%20filter%20limits%20the%20results%20to%20instruments%20laid%20before%20both%20Houses%20using%20the%20step%20id%20for%20the%20'Laid%20before%20the%20House%20of%20Lords'%20step.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi%20.%0A%0A%20%20%20%20%3Fbi%20%3AbusinessItemHasProcedureStep%20%3FDebateId%20%3B%0A%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate%20.%0A%0A%20%20%20%20%3FDebateId%20%3AprocedureStepName%20%3FCommonsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId%20IN%20(id%3AADYK7qyp%2C%20id%3AFLHAXypO))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%20House%20of%20Commons%2C%20the%20two%20step%20ids%20are%20for%20the%20Commons%20debate%20steps%20-%20Chamber%20debate%20or%20Delegated%20Legislation%20Committee%20debate.%20Instruments%20can%20only%20be%20debated%20in%20the%20House%20of%20Commons%20once.%20We've%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%20that%20have%20been%20debated%20in%20the%20Lords%20but%20not%20the%20Commons.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi3%20.%0A%0A%20%20%20%20%3Fbi3%20%3AbusinessItemHasProcedureStep%20%3FDebateId2%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate3%20.%0A%0A%20%20%20%20%3FDebateId2%20%3AprocedureStepName%20%3FLordsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId2%20IN%20(id%3AvOCSRhjw%2C%20id%3At6rhEBNk))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%20House%20of%20Lords%2C%20the%20two%20step%20ids%20are%20for%20the%20Lords%20debate%20steps%20-%20Chamber%20debate%20or%20Grand%20Committee%20debate.%20Instruments%20can%20be%20debated%20in%20the%20House%20of%20Lords%20twice%2C%20once%20in%20Grand%20Committee%20and%20then%20later%20in%20the%20main%20Chamber%20so%20instruments%20may%20appear%20more%20than%20once%20in%20the%20results.%20We've%20also%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%20that%20have%20been%20debated%20in%20the%20Commons%20but%20not%20the%20Lords.%0A%0A%20%20MINUS%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi5%20.%0A%0A%20%20%20%20%3Fbi5%20%3AbusinessItemHasProcedureStep%20%3FwithdrawnId%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate5%20.%0A%0A%20%20%20%20%3FwithdrawnId%20%3AprocedureStepName%20%3Fwithdrawn%20.%0A%0A%20%20%20%20FILTER%20(%3FwithdrawnId%20IN%20(id%3ALkpqQD8q%2C%20id%3AVQx4bcZV))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20for%20negation%2C%20we're%20limiting%20the%20results%20to%20not%20show%20instruments%20withdrawn%20from%20the%20House.%20The%20reason%20for%20this%20is%20because%20the%20results%20would%20become%20diluted%20with%20instruments%20that%20have%20not%20and%20will%20never%20be%20debated%20and%20there%20are%20rather%20a%20lot%20of%20them.%20For%20more%20information%20on%20these%20instruments%20please%20see%20the%20withdrawn%20query%3A%0A%20%20%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fmeta%2Fqueries%2Finstrument-types%2Fstatutory-instruments%2F%23withdrawn-statutory-instruments%0A%7D&endpoint=https%3A%2F%2Fapi.parliament.uk%2Fsparql&requestMethod=POST&tabTitle=Query%201&headers=%7B%7D&contentTypeConstruct=text%2Fturtle%2C*%2F*%3Bq%3D0.9&contentTypeSelect=application%2Fsparql-results%2Bjson%2C*%2F*%3Bq%3D0.9&outputFormat=Table)


