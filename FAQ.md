
Note: this FAQ applies to Linux servers. Other systems might behave differently.

## Q: How do I begin?
  
**A:** 

- [Download](http://download.elexis.info/elexis-server/products/master/) the server binaries and unzip them in an appropriate directory.
- create a directory $HOME/elexis-server, copy the [connection settings](https://github.com/elexis/elexis-server/blob/master/bundles/es.core.connector.elexis/rsc/devel/elexis-connection.xml) and the [shiro access definitions](https://github.com/elexis/elexis-server/blob/master/bundles/es.core/shiro.ini) to that directory and edit them according to your needs.
- cd &lt;server-directory&gt;, then ./linux-start
- telnet localhost 7234 (**not** localhost:7234 as the linux-start output says)
- es_p2 features install info.elexis.server.fhir.rest.core.feature.feature.group
- Launch a browser and navigate to http://localhost:8380/fhir/Patient?name=&lt;some patient name part&gt;

## Q: The server won't start

**A:**

- consult $HOME/elexis-server/logs
- make sure, your elexis database has a locale-config (`select wert from config where param='locale';
`). If this query returns an empty set, find out your machine's locale by typing `locale` in the terminal. Then insert that in the 'config' table, as in: `insert into config (param,wert) values ("locale","de_CH.UTF-8");`
- make sure, your table names are lowercase and the mysql server is set to ignore case. Instructions [here](https://github.com/rgwch/elexis-ungrad/wiki/tipps)
- Reinstall the fhir core bundle: `es_p2 features uninstall info.elexis.server.fhir.rest.core.feature.feature.group`, then `es_p2 features install info.elexis.server.fhir.rest.core.feature.feature.group`in the elexis-server telnet console.


## Q: What Types of FHIR Resources are supported?

**A:**
- Patient: (only /Patient?name=xxx is supported, name and firstname are matched; returns a list of matching Patients)

- Encounter: (/Encounter?patient=id is supported; returns a list of encounters for the given patient.)

- Condition 
- Organization
- ProcedureRequest
- Coverage
- CodeSystem
- Practitioner
- StructureDefinition
- Observation
- MedicationOrder
- OperationDefinition
- Claim



## Q: How do I make sure that the server listens only to my VPN address?

**A:** ?

## Q: How do I configure https:// - connections?

## Q: Is there any authentication/authorisation?
