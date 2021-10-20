Measurements are at the core of science. The following specifies which types and relations can be used to express quantities and their units.

Quantities have specific values that should be specified using the 'has value' datatype property and the value restricted to a set of datatypes supported by OWL including owl:real, xsd:double, xsd:float, xsd:integer. Units can be specified using the unit ontology with the 'has unit' object property. Quantities are the result of a measurement process, and as such can also be time indexed to a time instant or time interval (which itself is an object that specified as an xsd:dateTime). Finally, quantities are an attribute of the entity that was measured.

     'quantity' 
     subClassOf 
      'has value' some Literal ### consider owl:real (xsd:float, xsd:double, xsd:int, xsd:long) 
      and 'has unit' only 'measurement unit' 
      and 'is output of' only 'measurement process' 
      and 'is attribute of' some 'entity' 
      and 'measured at' some ('time instant' or 'time interval' and 'has value' some xsd:dateTime) #optional

Thus, entities can be described in terms of their quantified attributes as follows: 

      'entity' 
      subClassOf 
       'has attribute' some ( 'quantity' that 'has value' some Literal and 'has unit' some 'measurement unit' )

Sometimes, it is desirable to express that the value of a part of an entity: 

      'measurement of x' 
      subClassOf 
       'quantity' 
       and 'has value' some Literal 
       and 'has unit' some 'measurement unit' 
       and 'is attribute of' some ( 'object' and 'is part of' some 'object' )

Finally, we can represent the generation of a quantity as follows: 

      'measuring process' 
      subClassOf 
       'process' 
       and 'has agent' some 'object' # the agent (person, software, etc) initiating the measurement 
       and 'has target' some ('has capability' some 'to be measured') # the entity being measured 
       and 'has output' some 'quantity' # the measurement (see above) 
       and 'has attribute' some 'time interval' # the time at which the measuring took place 
       and 'has participant' some (object and 'has function' some 'to measure') # the device used to undertake the measurement, if any 
       and 'is specified by' some 'effective specification' # a the protocol followed, if any

The measuring process above specifies that the output of the process is the creation of a quantity. However, qualitative testing using surveys or questionnaires may record textual or categorical selections. 

     'filling a survey'
     subClassOf
     'process'
     and 'has agent' some 'object'
     and 'has target' some 'entity'
     and 'has input' some (object and 'has function' some 'to record') # e.g. a survey
     and 'has output' some 'information content entity' # e.g. a completed survey
     
Similarly, physician can use a number of tests including a mental health survey to make a diagnosis based on the signs and symptoms of a patient.  

     'performing a cognitive test'
     subClassOf 
     'process'
     and 'has agent' some 'trained expert'
     and 'has target' some 'patient'
     and 'has input' some 'cognitive test' # e.g. Montreal Cognitive Assessment (MoCA)
     and 'has output' some 'cognitive test result' # e.g. a measurement with value of 22

     'obtaining a diagnosis'
     subClassOf
     'process'
     and 'has agent' some 'physician'
     and 'has target' some 'patient'
     and 'has input' some 'cognitive test result'  #e.g.  measurement value of 22
     and 'has output some ('diagnosis' and 'is attribute of' some 'patient')

     'diagnosis'
     subClassOf
     'information content entity'
     and 'refers to' some 'mild cognitive impairment' 
     and 'is attribute of' some patient
     
Cognitive tests such as the [Montreal Cognitive Assessment](https://www.parkinsons.va.gov/resources/MOCA-Test-English.pdf) are composed of a set of questions, the answers of which are either written down (e.g. which animal is drawn?), drawn (draw an analog clock at a certain time), or vocalized and the ability to do so is recorded by the tester (e.g. read the list of digits and repeat in forward or backward order). Thus, it is important to be able to both express the test as a set of questions, and to capture the responses or observation.

    'Montreal Cognitive Assessment'
    subClassOf 
    'document'
    and 'has part' some "MOCA naming section"

    "MOCA naming section"
    subClassOf
    'document section'
     that 'has title' value "NAMING"
     and 'has part' some ('drawing' that 'represents' some 'lion')
     and 'is about' some ('function' that 'to name') e.g. # picture of lion
 
    'MOCA naming section test result'
    subClassOf
    'answer'
    that 'has value' value "lion"
    and 'has attribute' some (
     'score'
     that 'has value' value "1"
    )
     

     



