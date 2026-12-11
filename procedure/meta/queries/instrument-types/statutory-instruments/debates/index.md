# Debates on statutory instruments

All affirmative instruments, unless withdrawn, revoked or lapsed, will be debated in the House of Commons and, if laid, in the House of Lords. Negative instruments can also be debated in either House if a prayer has been tabled against the instrument and time has been allocated.


## Affirmative instruments 

The following queries are separated by where affirmative instruments were laid, whether it be in the House of Commons only or both Houses. The second query will show the debates of both Houses. 

* [Instruments laid before the House of Commons only](https://shorter.matdata.eu/dt) 

* [Instruments laid before both Houses](https://matgui.matdata.eu/#query=%23%20This%20query%20uses%20classes%20from%20UK%20Parliament's%20procedure%20ontology%3A%0A%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fprocedure-ontology.html.%0A%0A%23%20All%20affirmative%20instruments%2C%20unless%20withdrawn%20or%20lapsed%2C%20will%20be%0A%23%20debated%20in%20the%20House%20of%20Commons%20and%2C%20if%20laid%2C%20in%20the%20House%20of%20Lords.%0A%23%20This%20query%20looks%20for%20affirmative%20instruments%20laid%20before%20the%20House%0A%23%20of%20Commons%20AND%20the%20House%20of%20Lords.%20The%20query%20does%20limit%20the%20results%0A%23%20to%20instruments%20that%20have%20not%20been%20withdrawn%20and%20will%20also%20include%0A%23%20instruments%20not%20yet%20debated%20in%20one%20House%20or%20both%20Houses%20yet.%0A%0APREFIX%20%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2Fschema%2F%3E%0APREFIX%20rdfs%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0APREFIX%20id%3A%20%3Chttps%3A%2F%2Fid.parliament.uk%2F%3E%0A%0A%23%20The%20above%20rows%20describe%20where%20the%20datasets%20that%20this%20query%20is%20built%20on%20come%20from.%0ASELECT%20DISTINCT%20%3FSI%20%3FSIname%20%3FlaidDate%20%3FlayingBodyName%20%3Fproc%20%3FprocName%20%3FworkPackage%20%3FCommonsDebate%20%3Fdate%20%3FLordsDebate%20%3Fdate3%0AWHERE%20%7B%0A%20%20%23%20The%20select%20row%20is%20identifying%20what%20information%20to%20return%20from%20the%20query.%0A%20%20%23%20These%20are%20all%20variables%20from%20the%20query%20below.%0A%0A%20%20%23%20SPARQL%20variables%20start%20with%20a%20%3F%20and%20can%20match%20any%20node%0A%20%20%23%20(resource%20or%20literal)%20in%20the%20RDF%20dataset.%0A%0A%20%20%3FSI%20a%20%3AStatutoryInstrumentPaper%20.%0A%0A%20%20%23%20An%20SI%20is%20considered%20a%20workpackageable%20thing%20which%20is%20the%20focus%0A%20%20%23%20of%20a%20workpackage.%0A%0A%20%20%3FSI%20rdfs%3Alabel%20%3FSIname%20%3B%0A%20%20%20%20%20%20%3AlaidThingHasLaying%2F%3AlayingHasLayingBody%2F%3Aname%20%3FlayingBodyName%20.%0A%0A%20%20%3FSI%20%3AlaidThingHasLaying%2F%3AlayingDate%20%3FlaidDate%20.%0A%0A%20%20%3FSI%20%3AworkPackagedThingHasWorkPackage%20%3FworkPackage%20.%0A%0A%20%20%23%20A%20workpackage%20is%20a%20group%20of%20business%20items%20under%20a%20procedure%0A%20%20%23%20or%20as%20determined%20by%20a%20committee%2C%20for%20example%3A%20business%20items%0A%20%20%23%20considered%20during%20the%20passage%20of%20a%20particular%20Statutory%20Instrument.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasProcedure%20%3Fproc%20.%0A%0A%20%20FILTER%20(%3Fproc%20IN%20(id%3AiWugpxMn%2C%20id%3AH5YJQsK2%2C%20id%3A1HAWKzS2%2C%20id%3AiAISgq1R%2C%20id%3AkgFvgMIf%2C%20id%3AdWV8Yjj6))%0A%0A%20%20%3Fproc%20%3Aname%20%3FprocName%20.%0A%0A%20%20%23%20Statutory%20instruments%20can%20be%20laid%20under%20a%20number%20of%20procedures%0A%20%20%23%20with%20all%20having%20different%20routes%20through%20Parliament.%0A%20%20%23%20This%20filter%20limits%20the%20results%20to%20look%20for%20instruments%20that%20have%0A%20%20%23%20been%20laid%20under%20one%20of%20the%20affirmative%20procedures%2C%20such%20instruments%0A%20%20%23%20must%20be%20debated%20and%20approved%20by%20the%20House%20unless%20the%20instrument%0A%20%20%23%20has%20been%20withdrawn%20or%20lapses.%0A%0A%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3FLordsLaid%20.%0A%0A%20%20%3FLordsLaid%20%3AbusinessItemHasProcedureStep%20id%3ApuVMaN7t%20.%0A%0A%20%20%23%20A%20business%20item%20is%20an%20item%20of%20business%20conducted%20either%20within%0A%20%20%23%20or%20outside%20Parliament.%20For%20example%3A%20the%20tabling%20of%20an%20early%20day%0A%20%20%23%20motion%2C%20a%20laying%20of%20a%20paper%2C%20the%20making%20of%20a%20statutory%20instrument%0A%20%20%23%20by%20a%20government%20minister.%20This%20filter%20limits%20the%20results%20to%0A%20%20%23%20instruments%20laid%20before%20both%20Houses%20using%20the%20step%20ID%20for%20the%0A%20%20%23%20'Laid%20before%20the%20House%20of%20Lords'%20step.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi%20.%0A%0A%20%20%20%20%3Fbi%20%3AbusinessItemHasProcedureStep%20%3FDebateId%20%3B%0A%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate%20.%0A%0A%20%20%20%20%3FDebateId%20%3AprocedureStepName%20%3FCommonsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId%20IN%20(id%3AADYK7qyp%2C%20id%3AFLHAXypO))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%0A%20%20%23%20House%20of%20Commons%2C%20the%20two%20step%20IDs%20are%20for%20the%20Commons%20debate%20steps%3A%0A%20%20%23%20Chamber%20debate%20or%20Delegated%20Legislation%20Committee%20debate.%0A%20%20%23%20Instruments%20can%20only%20be%20debated%20in%20the%20House%20of%20Commons%20once.%0A%20%20%23%20We've%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%0A%20%20%23%20that%20have%20been%20debated%20in%20the%20Lords%20but%20not%20the%20Commons.%0A%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi3%20.%0A%0A%20%20%20%20%3Fbi3%20%3AbusinessItemHasProcedureStep%20%3FDebateId2%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate3%20.%0A%0A%20%20%20%20%3FDebateId2%20%3AprocedureStepName%20%3FLordsDebate%20.%0A%0A%20%20%20%20FILTER%20(%3FDebateId2%20IN%20(id%3AvOCSRhjw%2C%20id%3At6rhEBNk))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20looking%20for%20instruments%20that%20were%20debated%20in%20the%0A%20%20%23%20House%20of%20Lords%2C%20the%20two%20step%20IDs%20are%20for%20the%20Lords%20debate%20steps%3A%0A%20%20%23%20Chamber%20debate%20or%20Grand%20Committee%20debate.%0A%20%20%23%20Instruments%20can%20be%20debated%20in%20the%20House%20of%20Lords%20twice%2C%20once%20in%0A%20%20%23%20Grand%20Committee%20and%20then%20later%20in%20the%20main%20Chamber%20so%20instruments%0A%20%20%23%20may%20appear%20more%20than%20once%20in%20the%20results.%0A%20%20%23%20We've%20also%20made%20this%20an%20optional%20filter%20in%20case%20there%20are%20instruments%0A%20%20%23%20that%20have%20been%20debated%20in%20the%20Commons%20but%20not%20the%20Lords.%0A%0A%20%20MINUS%20%7B%0A%20%20%20%20%3FworkPackage%20%3AworkPackageHasBusinessItem%20%3Fbi5%20.%0A%0A%20%20%20%20%3Fbi5%20%3AbusinessItemHasProcedureStep%20%3FwithdrawnId%20%3B%0A%20%20%20%20%20%20%20%20%20%3AbusinessItemDate%20%3Fdate5%20.%0A%0A%20%20%20%20%3FwithdrawnId%20%3AprocedureStepName%20%3Fwithdrawn%20.%0A%0A%20%20%20%20FILTER%20(%3FwithdrawnId%20IN%20(id%3ALkpqQD8q%2C%20id%3AVQx4bcZV))%0A%20%20%7D%0A%0A%20%20%23%20This%20filter%20is%20for%20negation%2C%20we're%20limiting%20the%20results%20to%20not%0A%20%20%23%20show%20instruments%20withdrawn%20from%20the%20House.%20The%20reason%20for%20this%0A%20%20%23%20is%20because%20the%20results%20would%20become%20diluted%20with%20instruments%0A%20%20%23%20that%20have%20not%20and%20will%20never%20be%20debated%20and%20there%20are%20rather%0A%20%20%23%20a%20lot%20of%20them.%0A%20%20%23%20For%20more%20information%20on%20these%20instruments%20please%20see%3A%0A%20%20%23%20https%3A%2F%2Fukparliament.github.io%2Fontologies%2Fprocedure%2Fmeta%2Fqueries%2Finstrument-types%2Fstatutory-instruments%2F%23withdrawn-statutory-instruments%0A%7D&endpoint=https%3A%2F%2Fapi.parliament.uk%2Fsparql&requestMethod=POST&tabTitle=Query&headers=%7B%7D&contentTypeConstruct=text%2Fturtle%2C*%2F*%3Bq%3D0.9&contentTypeSelect=application%2Fsparql-results%2Bjson%2C*%2F*%3Bq%3D0.9&outputFormat=Table)

### Affirmative instruments not debated before being approved

Affirmative instruments are usually debated before the Question to approve the instrument is put before the House. Occasionally, for different reasons, an instrument may not be debated and the Question be put forthwith. The following queries show these instruments. 

* [Affirmative instruments not debated in the Commons](https://shorter.matdata.eu/du)

* [Affirmative instruments not debated in the Lords](https://shorter.matdata.eu/dv)

### Statement by the Chair of a DLC that there can be no further debate on the instrument 

In the House of Commons a debate on a statutory instrument will either happen in a delegated legislation committee(DLC) or the Chamber. A debate will only take place once. To indicate that a debate has taken place in a DLC, there will be a motion to consider agreed or disagreed at the end of the debate. In February 2023 we saw a situation where an instrument's motion to consider was [not formally moved](https://hansard.parliament.uk/commons/2023-01-30/debates/96848969-f111-438d-88a0-11801179c9e4/EnergyBillReliefScheme(Non-StandardCases)Regulations2023EnergyBillsSupportSchemeAndAlternativeFuelPaymentPass-ThroughRequirement(NorthernIreland)Regul#contribution-008A3514-9E37-446B-8C59-9DA4C0A3FB06) at the end of debate. This should not have happened. Instead, the motion to approve the instrument that takes place in the Chamber was intended to be delayed. The motion to consider should have gone through as normal. At the end of debate the Minister indicated the instrument would be brought back to DLC for further debate. 

As this contradicts the notion that an instrument will only be debated once, when the instrument was brought back to DLC the [Chair made it clear](https://hansard.parliament.uk/commons/2023-02-06/debates/7ee068b5-2e22-44e3-804d-b68f9a189bcb/EnergyBillsSupportSchemeAndAlternativeFuelPaymentPass-ThroughRequirement(NorthernIreland)Regulations2023#contribution-295C514B-3CF0-40AE-9CF2-B51284531611) that further debate would not take place and the question on the motion to consider would be put immediately. 

As agreed with the Clerk of Legislation, we did not reflect this DLC as a debate. Instead we added a new step to the made affirmative map to show that a statement was made by the Chair and that the question was put immediately. 

* [Statement by the Chair that there can be no further debate on the instrument](https://shorter.matdata.eu/dw) 

### Type of debate

The following queries break the above queries down further into type of debate so whether they took place in the chamber or in committee. 

* [House of Commons chamber](https://shorter.matdata.eu/dx) 

* [House of Commons Delegated Legislation Committee](https://shorter.matdata.eu/dy) 

* [House of Lords chamber](https://shorter.matdata.eu/dz) 

* [House of Lords Grand Committee](https://shorter.matdata.eu/e0) 

## Negative instruments

The following queries look at instruments that had a prayer tabled against them in one House and then debated. We've not grouped instruments by which House they were laid into because negative instruments will only be debated in a House where a prayer has been tabled and this does not always happen in both Houses. The queries also show the type of prayer tabled for information. 

* [Instruments debated in the Commons after a prayer was tabled](https://shorter.matdata.eu/e1)

* [Instruments debated in the Lords a prayer was tabled](https://shorter.matdata.eu/e2)

### Type of debate

As above, these queries break the queries down further into type of debate so if you're only interested in debates that took place in a Delegated Legislation Committee or a Grand Committee.

* [House of Commons chamber](https://shorter.matdata.eu/e3)

* [House of Commons Delegated Legislation Committee](https://shorter.matdata.eu/e4)

* [House of Lords chamber](https://shorter.matdata.eu/e5)

* [House of Lords Grand Committee](https://shorter.matdata.eu/e6)
