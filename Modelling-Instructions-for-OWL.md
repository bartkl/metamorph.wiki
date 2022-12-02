## Introduction

The Web Ontology Language (owl) is the standard we use to model data vocabularies. It's foundation on predicate logic and the open world assumption, makes that it allows us to model definitions in a manner that makes them reusable across use cases (applications/datasets).


## Annotations

The things we want to define in our vocabulary models might have labels and definitions in different languages. Metamorph uses the labels to render the objects in a schema in a specific language if so specified. If the schema supports this, it will also render the definitions inside the schema. For the definition, the value with the @en language tag is used by default.

```ttl
ex:ClassA a owl:Class ;
    skos:prefLabel "ClassA"@en ;
    skos:prefLabel "KlasseA"@nl ;
    skos:definition "A class that can be used for the purposes of this definition"@en ;
    skos:definition "een Klasse die gebruikt kan worden ten behoeve van "@nl .

```

As you can see, metamorph prefers the use of skos annotations. However, many standards annotate their definitions with rdfs:label and rdfs:commment. So metamorph supports this syntax as well. However, if multiple labels/comments in the same language are assigned to the same class, this might result in unexpected behavior in how these annotations are added to the schema. 

```ttl
ex:ClassA a owl:Class ;
    rdfs:label "ClassA"@en ;
    rdfs:label "KlasseA"@nl ;
    rdfs:comment "A class that can be used for the purposes of this definition"@en ;
    rdfs:comment "een Klasse die gebruikt kan worden ten behoeve van "@nl .

```


## Things 
In this section we'll look at how to model things and sets of things

### Sets of things (Classes)

In data we often want to use 1 definition to describe many individuals. For example, we want a way to talk about all cars as supposed to having to list all the cars we want to refer to individually. In OWL, this is modelled using the owl:Class.

An example with a label and a defintion in two languages can be found below.

```ttl
ex:ClassA a owl:Class ;
    skos:prefLabel "ClassA"@en ;
    skos:prefLabel "KlasseA"@nl ;
    skos:definition "A class that can be used for the purposes of this definition"@en ;
    skos:definition "een Klasse die gebruikt kan worden ten behoeve van "@nl .


```

### Individual things (records)

Individuals are typically the individual things about which we store information. In the context of data modelling and schema generation, we use them to model enumerations in an enumerated class. 

```ttl
ex:individual1 a ex:SomeEnumeration ;
    skos:prefLabel "IndividualOne"@en ;
    skos:prefLabel "IndividuEen"@nl ;
    skos:definition "an example individual that may be one choice in an enumerated class"@en .
```

### Relationships Between Sets Of Things
Sometimes we know something about how sets of things relate to each other that we want to express in a model.

#### Subset relation
If all individuals of set A are also members of set B than we can say that set A is a subset of set B. An example if this would be that all Dogs are Mammals. 

 In Owl, this is modelled using the subClassOF relationship.

```ttl
ex:ClassA a owl:Class ;
    rdfs:subClassOf ex:ClassB .
```


#### Disjoint sets

Sometimes we know that two sets share no individuals. An example is the set of Fish and the set of Mammals. 

```ttl
ex:ClassA a owl:Class ;
    owl:disjointWith ex:ClassC .
```

While this relationship is not typically used in rendering schema's, declaring that two sets are disjoint can give a lot of context to the intended meaning of a definition and can be very useful when integrating datasets from different domains


## Properties of things

Now that we are able to define things, we'd like to also be able to define characteristics of these things.

### Simple value properties of things (DatatypeProperties)

Many properties we'd like to capture about things take simple values, such as 'name' or 'age'. For this we use the owl:DatatypeProperty.

```ttl
ex:name a owl:DatatypeProperty ;
    skos:prefLabel "Naam"@nl ;
    skos:definition "The symbol by which a person, place or thing is known" @en ;
    rdfs:domain owl:Thing ;
    rdfs:range xsd:string .
```

Out of the box, metamorph knows how to translate the primitive value definitions specified in the xsd namespace to the primitive values as defined in, the different target schema definitions

### Relationships between things (ObjectProperties)

Other properties of things are actually relationships between things. For example "livesIn" is a property of a person, but the value is typically a settlement or region about which we want to say other things.  

```ttl
ex:livesIn a owl:ObjectProperty ;
    skos:prefLabel "woontIn"@nl ;
    skos:definition "The place in which a person resides"@en ;
    rdfs:domain ex:Person ;
    rdfs:range ex:Settlement , ex:Region, ex:Country .
```

### Special Relationships
Sometimes relationships behave in a specific way.

#### Transitive ObjectProperties

Sometimes relationships are transitive, meaning that if 

- a-b is true
- and b-c is true, then
- a-c is also true

Examples are 'smaller than' or 'is contained within'. 

In owl, this is modelled with the owl:TransitiveProperty relationship. All owl:TransitiveProperty are also owl:ObjectProperties and may be interpreted as such.

```ttl
ex:smallerThan a owl:TransitiveProperty ;
    skos:definition "when one thing is smaller than another thing"@en ;
    rdfs:domain ex:PhysicalObject ;
    rdfs:range ex:PhysicalObject .
```

#### Symmetric ObjectProperties

Sometimes a relationship from a-b is automatically also true for b-a. For instance 'hasFamilyMember'. In owl, this is modelled as a owl:SymmetricProperty

```ttl
ex:isColleagueOF a owl:SymmetricProperty ;
    skos:label "isCollegaVan"@nl ; 
    skos:definition "relates a person to another person they are working with"@en ;
    rdfs:domain ex:Person ;
    rdfs:range ex:Person ;
```

### Relationships between properties

Sometimes we want to specify how different properties relate to each other.

#### SubProperties

Sometimes a relation is a special case of another relation. For example hasSibling and hasFamilyMember. This is mostly relevant for when you want to query data, in which case a query on 'hasFamilyMember' should ideally also return the hasSibling relation. his is modelled using rdfs:subPropertyOf

```ttl
ex:hasSibling a owl:SymmetricProperty ;
    rdfs:subPropertyOf ex:hasFamilyMember ; 
    skos:definition "When two people share 1 or more parents"@en ;
    rdfs:domain ex:Person ;
    rdfs:range ex:person
```

#### Inverse Properties

Sometimes there are relationships that the inverse of each other. For example a person has a 'wrote' relationship to a book, than that book has a 'was written by' relationship to the person. This is modelled using the owl:inverseOf relationship

```ttl
ex:wrote a owl:ObjectProperty ;
    owl:inverseOf ex:wasWrittenBy ;
    skos:definition "the relationship between the author and w written work"@en ;
    rdfs:domain ex:Person ;
    rdfs:range ex:Book, ex:Poem, ex:Essay, ex:Report .
```

Most schema's ignore this information, but for generating UML Class Diagrams this is useful information, as it significantly reduces the amount of association lines that need to be drawn. 

