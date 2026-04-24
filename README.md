# AF01 — Artifact Structural Protocol

A minimal protocol to determine whether a unit qualifies as an artifact.

---

## PURPOSE

Define invariant conditions for artifact existence
and provide a structure for evaluation.

---

## START

### BASE LAYER

- [definition](core/definition.md)  
→ what an artifact is  

- [invariants](core/invariants.md)  
→ non-negotiable existence conditions   

---

### EXECUTION LAYER

- [application](protocol/application.md)  
→ operational sequence  

---

### STRUCTURE LAYER

- [structure](structure/structure.md)  
→ internal composition and reading order 

- [types](structure/types.md)  
→ structural classification 

---

### VALIDATION LAYER

- [validation](validation/validation.md)  
→ evaluation process  

- [invalidation](validation/invalidation.md)  
→ failure conditions  

---

### SCOPE

- [scope](scope/scope.md)  
→ applicability boundaries  

---

### META

- [public metadata](meta/meta.public.json)  
→ portable identity  

- [internal metadata](meta/meta.internal.json)  
→ structural trace and system context  

---

## CASES

- [valid cases](cases/valid/)  
→ expected VALID  

- [invalid cases](cases/invalid/)  
→ expected INVALID  

---

## WHAT THIS IS

A protocol.

It defines:

- structural existence  
- evaluation mechanism  
- artifact boundaries  

---

## WHAT THIS DOES

Takes a unit as input and produces:

VALID  
or  
INVALID  

---

## WHAT THIS IS NOT

- not a generator  
- not an optimizer  
- not a runtime system  

It does not create artifacts.  
It determines if they qualify as artifacts.

---

## SCOPE SUMMARY

- bounded to structural existence  
- independent