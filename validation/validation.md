# VALIDATION

Determines whether a unit qualifies as an artifact.

---

## INPUT

A unit structured as an artifact candidate.

---

## OUTPUT

One of:

VALID  
INVALID  

---

## VALIDATION MAP

An artifact is VALID only if all conditions are satisfied:

1. structural existence  
2. identity  
3. traceability (if declared)
4. invariant compliance  

Failure in any condition:

→ INVALID

---

## PROCESS

Execute the following sequence:

---

### 1. LOAD STRUCTURE

Read:

- meta/meta.public.json  
- meta/meta.internal.json   

- definition.md  
- invariants.md   

---

### 2. VERIFY STRUCTURE

Check presence of:

- definition.md  
- invariants.md  
- meta/meta.public.json  

If any missing:

→ INVALID  
→ stop  

---

### 3. VERIFY IDENTITY

From meta:

- artifact_id  
- version  
- type  

If any missing:

→ INVALID  
→ stop  

---

### 4. VERIFY REFERENCES (IF PRESENT)

From meta.internal:

- origin_trace  
- origin_anchor (optional)  

If present:

- must be readable  
- must follow defined format  

If malformed:

→ INVALID  
→ stop  

---

### 5. APPLY STRUCTURAL INVARIANTS

Evaluate all conditions defined in:

- invariants.md  

For each invariant:

- if satisfied → continue  
- if not satisfied → INVALID → stop 

Only invariants that can be evaluated from structure and metadata are applied.

---

### 6. FINAL DECISION

If all steps pass:

→ VALID  

---

## FAILURE CONDITIONS

Return INVALID if:

- required structure is missing  
- identity is incomplete  
- references are malformed  
- any invariant fails  

---

## EXECUTION RULE

- evaluation is sequential  
- evaluation stops at first failure  
- no interpretation is allowed  

---

## RESULT HANDLING

Validation does not produce side effects on the artifact.

Any persistence must occur outside the artifact boundary.

---

## NOTE

Validation uses:

- structure  
- metadata  
- invariants  

It does not:

- modify the unit  
- generate new structure  
- require external context