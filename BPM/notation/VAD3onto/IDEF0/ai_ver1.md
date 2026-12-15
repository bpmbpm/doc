## 1
DS: Составь онтологию IDEF0

Ниже — компактная **OWL-онтология метамодели IDEF0**. Это практическая модель, а не официальный стандарт; она покрывает основные сущности IDEF0: модель, диаграммы, функции/активности, стрелки ICOM, декомпозицию, туннельные и вызовные стрелки.

## 1. Классы

```text
Model
Diagram
  ContextDiagram
  ChildDiagram
Activity            # функция / блок IDEF0
Arrow               # стрелка ICOM
  BoundaryArrow     # граничная стрелка
  TunnelArrow       # туннельная стрелка
  CallArrow         # стрелка вызова
ICOMConnection      # реификация связи Activity–Arrow–Role
ICOMRole
  InputRole
  ControlRole
  OutputRole
  MechanismRole
Node
  Activity
  Boundary
```

## 2. Основные свойства

**Объектные свойства:**

- `hasDiagram`: `Model → Diagram`
- `hasActivity`: `Diagram → Activity`
- `hasArrow`: `Diagram → Arrow`
- `hasDecomposition`: `Activity → Diagram`
- `decomposesActivity`: `Diagram → Activity` — обратное к `hasDecomposition`
- `hasParentActivity` / `hasChildActivity`: `Activity → Activity`
- `hasParentDiagram` / `hasChildDiagram`: `Diagram → Diagram`
- `hasICOMConnection`: `Activity → ICOMConnection`
- `connectionArrow`: `ICOMConnection → Arrow`
- `connectionRole`: `ICOMConnection → ICOMRole`
- `hasInput`, `hasControl`, `hasOutput`, `hasMechanism`: `Activity → Arrow`
- `inputOf`, `controlOf`, `outputOf`, `mechanismOf`: обратные свойства
- `arrowSource`, `arrowTarget`: `Arrow → Node`

**Свойства данных:**

- `activityNodeNumber`, `diagramNodeNumber`
- `arrowLabel`
- `icomCode`
- `purpose`, `viewpoint`, `status`, `author`, `date`

Важно: **ICOM-роль контекстна**. Одна и та же стрелка может быть `Output` для одной активности и `Input` для другой, поэтому связь «активность–стрелка–роль» лучше реифицировать через `ICOMConnection`.

## 3. Ключевые аксиомы

- `Model ⊑ ∃hasDiagram.Diagram`
- `Diagram ⊑ ∃hasActivity.Activity`
- `Activity ⊑ ∃hasICOMConnection.ICOMConnection`
- `ChildDiagram ⊑ ∃decomposesActivity.Activity`
- `ICOMConnection ⊑ ∃connectionArrow.Arrow ⊓ ∃connectionRole.ICOMRole`
- `ContextDiagram ⊑ Diagram`
- `BoundaryArrow, TunnelArrow, CallArrow ⊑ Arrow`

## 4. Turtle-скелет OWL-онтологии

```turtle
@prefix : <http://example.org/idef0#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

:IDEF0Ontology a owl:Ontology ;
    rdfs:label "IDEF0 Ontology"@en ;
    rdfs:comment "Практическая OWL-онтология метамодели IDEF0"@ru .

# Классы
:Model a owl:Class .
:Diagram a owl:Class .
:ContextDiagram a owl:Class ; rdfs:subClassOf :Diagram .
:ChildDiagram a owl:Class ; rdfs:subClassOf :Diagram .
:Activity a owl:Class .
:Arrow a owl:Class .
:BoundaryArrow a owl:Class ; rdfs:subClassOf :Arrow .
:TunnelArrow a owl:Class ; rdfs:subClassOf :Arrow .
:CallArrow a owl:Class ; rdfs:subClassOf :Arrow .
:ICOMConnection a owl:Class .
:ICOMRole a owl:Class .
:InputRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:ControlRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:OutputRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:MechanismRole a owl:Class ; rdfs:subClassOf :ICOMRole .
:Node a owl:Class .
:Boundary a owl:Class .
:Activity rdfs:subClassOf :Node .
:Boundary rdfs:subClassOf :Node .

# Объектные свойства
:hasDiagram a owl:ObjectProperty ;
    rdfs:domain :Model ; rdfs:range :Diagram .

:hasActivity a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Activity .

:hasArrow a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Arrow .

:hasDecomposition a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Diagram .

:decomposesActivity a owl:ObjectProperty ;
    owl:inverseOf :hasDecomposition .

:hasParentActivity a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Activity .

:hasChildActivity a owl:ObjectProperty ;
    owl:inverseOf :hasParentActivity .

:hasParentDiagram a owl:ObjectProperty ;
    rdfs:domain :Diagram ; rdfs:range :Diagram .

:hasChildDiagram a owl:ObjectProperty ;
    owl:inverseOf :hasParentDiagram .

:hasICOMConnection a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :ICOMConnection .

:connectionArrow a owl:ObjectProperty ;
    rdfs:domain :ICOMConnection ; rdfs:range :Arrow .

:connectionRole a owl:ObjectProperty ;
    rdfs:domain :ICOMConnection ; rdfs:range :ICOMRole .

:hasInput a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :inputOf .
:inputOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasControl a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :controlOf .
:controlOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasOutput a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :outputOf .
:outputOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:hasMechanism a owl:ObjectProperty ;
    rdfs:domain :Activity ; rdfs:range :Arrow ; owl:inverseOf :mechanismOf .
:mechanismOf a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Activity .

:arrowSource a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Node .

:arrowTarget a owl:ObjectProperty ;
    rdfs:domain :Arrow ; rdfs:range :Node .

# Свойства данных
:activityNodeNumber a owl:DatatypeProperty ;
    rdfs:domain :Activity ; rdfs:range xsd:string .

:diagramNodeNumber a owl:DatatypeProperty ;
    rdfs:domain :Diagram ; rdfs:range xsd:string .

:arrowLabel a owl:DatatypeProperty ;
    rdfs:domain :Arrow ; rdfs:range xsd:string .

:icomCode a owl:DatatypeProperty ;
    rdfs:domain :Arrow ; rdfs:range xsd:string .

:purpose a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:viewpoint a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:status a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:author a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

:date a owl:DatatypeProperty ;
    rdfs:domain :Model ; rdfs:range xsd:string .

# Аксиомы
:Model rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasDiagram ;
    owl:someValuesFrom :Diagram
] .

:Diagram rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasActivity ;
    owl:someValuesFrom :Activity
] .

:Activity rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :hasICOMConnection ;
    owl:someValuesFrom :ICOMConnection
] .

:ChildDiagram rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :decomposesActivity ;
    owl:someValuesFrom :Activity
] .

:ICOMConnection rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :connectionArrow ;
    owl:someValuesFrom :Arrow
] ;
rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty :connectionRole ;
    owl:someValuesFrom :ICOMRole
] .
```

Эту онтологию можно расширить SHACL-правилами: например, требовать у `Activity` хотя бы один `OutputRole`, запрещать `InputRole` и `OutputRole` для одной и той же пары «активность–стрелка» без явной реификации и т.п.

