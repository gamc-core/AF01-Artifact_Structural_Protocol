# INVALIDATION

Defines how validation failure is represented.

---

## OUTPUT

When validation fails, the system must return:

INVALID

Along with a structured failure object.

---

## INVALIDATION MAP

A unit is INVALID if any of the following conditions fail:

1. structural existence  
2. identity  
3. traceability (if declared)  
4. invariant compliance

---

## FAILURE OBJECT

The output must include:

- status  
- reason  
- stage  
- detail (optional)  

---

## FORMAT

Example:

{
  "status": "INVALID",
  "reason": "MISSING_STRUCTURE",
  "stage": "VERIFY_STRUCTURE",
  "detail": "definition.md not found"
}

---

## REASON TYPES

The following reason codes are allowed:

- MISSING_STRUCTURE  
- INVALID_IDENTITY  
- INVALID_REFERENCE  
- INVARIANT_FAILURE  

---

## STAGES

Failure must indicate the stage where it occurred:

- LOAD_STRUCTURE  
- VERIFY_STRUCTURE  
- VERIFY_IDENTITY  
- VERIFY_REFERENCES  
- APPLY_INVARIANTS  

---

## RULES

- only one failure is reported  
- first failure encountered terminates evaluation  
- no aggregation of errors  

---

## DETAIL FIELD

Optional.

Used to provide:

- missing file name  
- invalid field  
- malformed reference  

Must remain:

- concise  
- non-interpretative  

---

## EXECUTION

When a failure occurs:

1. stop validation  
2. construct failure object  
3. return INVALID + object  

---

## FAILURE MAPPING

STRUCTURAL EXISTENCE → MISSING_STRUCTURE  
IDENTITY → INVALID_IDENTITY  
TRACEABILITY → INVALID_REFERENCE  
INVARIANT COMPLIANCE → INVARIANT_FAILURE

---

## NOTE

Invalidation does not:

- attempt correction  
- re-run validation  
- interpret failure  

It only reports the first detected failure.
