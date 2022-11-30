
## Introduction

As input specification for metamorph, we use SHACL. However,
different schema's have different expressivity (constructs to model information) and so not all constructs that SHACL offers can meaningfully be translated into other schema formats. To this end, we use a specific subset of SHACL. On this page we'll explain how to model certain common phenomena and how to express those in SHACL in a way that metamorph can pick up on them en transform them to your desired schema.

## General background
Unlike in Object Orientation, relational modelling and many other modelling paradigms,
In linked data there is a difference between semantic definitions (modelled as owl:Class or rdfs:Class and rdf:property) and structural definitions (modelled as sh:NodeShape and sh:PropertyShape). 

on convention using UML for nodeshapes

We use the following namespace prefixes for the upcoming examples


```
prefix exsh: <http://example.com/Shapes#> .
prefix exvoc: <http://example.com/Shapes#> .
prefix sh: <http://www.w3.org/ns/shacl#> .
prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
prefix xsd: <http://example.com/ns#> .

```


## Class/NodeShapes

lets start with a simple class definition. In the UML Model. In SHACL this translates to a Nodeshape with a targetCLass corresponding to an owl/rdfs:Class as defined in your vocabulary 

![A simple class](./out/Class/Class.png)

this would be expressed in the following way in SHACL.

```
exsh:ExampleNodeShape a sh:NodeShape ; # the shape that definies the data structure.
    sh:targetClass exvoc:Class1 . # elements of this class will be validated against this NodeShape
```

### Class with attributes

![A class with attributes](./out/ClassWithAttributes/ClassWithAttributes.png
)

For these examples, we define attribute as a property with a primitive type (so basically an owl:DatatypeProperty)

Attributes become Property shapes in SHACL. There are two ways of modelling (that have the same meaning). Inline as blank nodes:

```
exsh:ExampleNodeShape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 ;
    sh:property [                   
        sh:path exvoc:attribute1 ;
        sh:datatype xsd:string ; 
        sh:maxCount 1 ;
    ] ;
    sh:property [
        sh:path exvoc:attribute2 ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:DateTime ;
    ] ;
    sh:property [
        sh:path exvoc:attribute3 ;
        sh:minCount 1 ;
        sh:datatype xsd:integer ;
    ]


```

Or as named individuals

```

exsh:ExampleNodeShape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 ;
    sh:property exsh:attribute1Shape ,
                exsh:attribute2Shape ,
                exsh:attribute3Shape .

exsh:attribute1Shape a sh:PropertyShape ;
    sh:path exvoc:attribute1 ;
    sh:datatype xsd:string ;
    sh:maxCount 1 .

exsh:attribute1Shape a sh:PropertyShape ;
    sh:path exvoc:attribute2 ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:datatype xsd:DateTime .

 exsh:attribute3Shape a sh:PropertyShape ;
    sh:path exvoc:attribute3 ;
    sh:minCount 1 ;
    sh:datatype xsd:integer .

```

These 2 representations are identical and will be interpreted in the same way. The decision to explicitly name (give it a URI) a sh:PropertyShape is up to the modeller, but if one PropertyShape is used on many NodeShapes, that its convenient to make it a named individual.

---
*Because the above representations are identical, for the rest of the examples we'll use the in-line/blank node notation.*

---



### Class with association

![A class with association](./out/ClassWithAssociation/ClassWithAssociation.png)


Associations, like attributes, are modelled as sh:PropertyShapes. The difference is that instead of using the sh:datatype attribute, associations point to another object. SHACL allows for 2 ways of doing this:

- sh:node
    - where you reference another sh:NodeShape, to which the data needs to conform
- sh:class
    - where you reference an owl:Class that the target resource needs to be an instance of  

While both are supported by the shacl standard and shacl validatiors, the difference in their meaning and implications make sh:node less ambiguous and therefore preferred for defining profiles.


Using sh:node, this would be modelled as such:

```
exsh:Class1Shape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 ;
    sh:property [
        sh:path exvoc:hasClass ;
        sh:maxCount 1 ;
        sh:node exsh:Class2Shape ;
    ] .

exsh:CLass2Shape a sh:NodeShape ;
    sh:targetClass exvoc:Class2 .


```

### Class with inheritance
![A class with inheritance](./out/ClassWithInheritance/ClassWithInheritance.png)

In the next example, we'll discuss inheritance. Inheritance is a tricky concept because it has a different meaning in semantic modelling and data structure modelling respectively.

- Semantic modelling
    - Any individual of the sub class/specialization is also an individual of the super class/generalization
    - For example: Rabbit is a Subclass of Mammal, Fluffy is a Rabbit, Fluffy is also a Mammal
    - In owl this modelled with the owl:subClassOf association.
- Data structure modelling
    - Any attribute or association that can be applied to the Superclass/generalization, may also be applied to the sub class/ specialization
    - For example: for administration purposes the Register would like to assign Buildings a document number. In their model, they decided to make Building a sub class of Document. Structurally, this allows them to define document number once and use it on anything they wish to identify, but this does not mean that a building 'is' a document.
    - in shacl this is modelled with the sh:and association

Defining model for schema generation, our focus is on data structure modelling. So we are interested in the sh:and behavior. As such the above situation is modelled as follows
 

```
exsh:Class1Shape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 ;
    sh:property [
        sh:path exvoc:attribute1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
    ] .

exsh:Class2Shape a sh:NodeShape ;
    sh:targetClass exvoc:Class2 ;
    sh:and exsh:Class1Shape.


```

---

*Note: the use of sh:and, is discouraged. In most situations shape models tend to relatively small, and so its better to 'flatten' the complex taxonomies you find in a semantic model, and just model the properties (attributes/associations) you need directly on the nodeshapes. There are some exceptions with large structural models where this becomes hard to manage. In those cases the use of sh:and is advisable, if only to make the maintenance of the model manageable*

---

### Enumerated class

![A class with an enumerated attribute](./out/ClassWithEnumeratedProperty/ClassWithEnumeratedProperty.png)

In this example we we'll discuss how to model an attribute that is supposed to have an enumerated value. In linked data, an enumerated class is also a class, and therefore the attribute is considered to be an association (owl:ObjectProperty) and in shacl, modelled with sh:node

```

exsh:Class1Shape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 ;
    sh:property [
        sh:path exvoc:attribute4 ;
        sh:minCount 1;
        sh:maxCount 1 ;
        sh:mode exsh:EnumeratedClassShape ;
    ] .

exsh:EnumeratedClassShape a sh:NodeShape;
    sh:in (
        exvoc:Red
        exvoc:Yellow
        exvoc:Green
    ).

```

## Conclusion

We have discussed the most common modelling constructs you will need to define the data structure model of a profile. Any of these can be combined to form more elaborate structures. If you limit yourself to these modelling constructs, your model can be easily transformed into most technology-specific schema's with metamorph.
