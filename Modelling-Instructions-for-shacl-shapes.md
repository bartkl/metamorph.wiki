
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
exsh:ExampleNodeShape a sh:NodeShape ;
    sh:targetClass exvoc:Class1 .
```

### Class with attributes

For these examples, we define attribute as a property with a primitive type (so basically an owl:DatatypeProperty)

![A class with attributes](./out/ClassWithAttributes/ClassWithAttributes.png
)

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

### Class with association

![A class with association](./out/ClassWithAssociation/ClassWithAssociation.png)

### Enumerated class

![A class with an enumerated attribute](./out/ClassWithEnumeratedProperty/ClassWithEnumeratedProperty.png)

### Class with inheritance

![A class with inheritance](./out/ClassWithInheritance/ClassWithInheritance.png)


