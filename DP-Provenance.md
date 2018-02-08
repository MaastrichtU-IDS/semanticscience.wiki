## Provenance
Provenance refers to the chronology of an object, including the circumstances around its origin (creation/discovery) and subsequent transfer of ownership or derivation.

### Process-Based Provenance
Creation (sio:creation) is the process by which an entity comes into existence, destruction (sio:destruction) is the process by which an entity ceases to exist, and modification (sio:modification) is the process by which an entity is modified (gains/loses parts, qualities, roles, dispositions, functions, etc) but retains its identity.

Processes can be described in terms of their participants in the following way: * 'has participant' (sio:has-participant) specifies entities that participate in a process * 'has agent' (sio:has-agent) specifies entities that direct or actively participate in the creation/modification/destruction/use of an object

* 'has input' specifies entities used in a process
* 'has target' specifies entities that are modified, but retain their identity
* 'has substrate' specifies entities that are consumed (or are sufficiently changed that they lose their canonical identity)
* 'has product' specifies new entities formed by the process

Process space and time can be specified by:
* 'is located in' specifies the space of processes 
* 'exists at' specifies the time instant (exact xsd:dateTime) or interval of processes (datatype range to specify the start and end date and times e.g. >= dateTime && <= dateTime).

### Object-Level Provenance
SIO offers several relations to specify the provenance relationship among objects. In the first case, we consider objects that were created by, is being provided by or have been obtained from a source.

* 'has source' specifies an origin of the object
* 'has creator' specifies the agent responsible for bringing the object into existence
* 'has provider' specifies the agent that provided the object
* 'derives from' specifies the object(s) from which this object was created from/with informational objects
* 'is version of' specifies the object for which this is based on
* 'is prior version of' / 'is subsequent version of' specifies the version order

[PROV](https://www.w3.org/TR/prov-overview/) is another specification for provenance using RDF/OWL. The model involves 3 types (Entity, Activity and Agent) and 7 relations (WasDerivedFrom, WasGeneratedBy, WasAssociatedWith, WasAttributedTo, WasInformedBy, Used and ActedOnBehalfOf). The main use cases presented include: Generation, Usage, Communication, Invalidation, Derivation, Revision, Quotation and Influence. 