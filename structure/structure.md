# STRUCTURE

Defines the internal composition of an artifact
and how it is organized for deterministic reading.

---

## ROOT

An artifact is a bounded file system unit.

Its structure is defined by:

- files  
- directories  
- metadata  

---

## 1. IDENTITY

Artifact identity is defined in metadata.

Location:

- meta/meta.public.json  
- meta/meta.internal.json

Fields:

- artifact_id  
- version  
- type  

---

## 2. CONTENT

Content is the set of files that define the artifact.

Core files:

- definition.md  
- invariants.md  
 

Additional content may exist in:

Extended core:
- types/
- structure/

Operative layer:
- protocol/  
- validation/  
- scope/  
 
Reading layer:
- cases/
- README
- LICENSE

---

## 3. REFERENCES

References link the artifact to its origin.

Location:

- meta/meta.internal.json  

Fields:

- origin_trace  
- origin_anchor (optional)  

Format:

- structural identifiers  
- generation-based references or equivalent  

---

## 4. ACCESS

Defines external access to the artifact.

Components:

- repository location  
- optional identifier  
- optional hash  

Location:

- meta/meta.public.json  
- meta/meta.internal.json  

---

## FILE ORGANIZATION

The artifact must follow this structure:

artifact_root/

- LICENSE  
- README.md  

- core/
  - definition.md  
  - invariants.md    

- protocol/
  - application.md  

- structure/
  - structure.md 
  - types.md 

- validation/
  - validation.md  
  - invalidation.md  

- cases/
  - valid/  
  - invalid/  

- scope/
  - scope.md  

- meta/
  - meta.public.json  
  - meta.internal.json  

---

## READING ORDER

To process an artifact:

1. read meta/meta.public.json  
2. read meta/meta.internal.json  
3. read core/definition.md  
4. read core/invariants.md  
5. read structure/types.md  
6. read protocol/application.md  
7. read structure/structure.md  
8. read validation/  
9. read cases/  

---

## OUTPUT

A complete read yields:

- identity  
- structure  
- references  
- access  

---

## NOTE

This document defines:

- composition  
- organization  
- reading order  

It does not define:

- validity  
- classification rules  
- execution logic