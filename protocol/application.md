# PROTOCOL

Operational sequence to produce an artifact.

---

## SEQUENCE

```
EXECUTE  
→ RECORD  
→ BOUND  
→ FIX  
→ ANCHOR  
```

---

## 1. EXECUTE

Run a real process.

Constraint:

- must produce a structural outcome  

Output:

- execution result  

---

## 2. RECORD

Capture the execution as persistent structure.

Allowed forms:

- cells  
- logs  
- state records  

Constraint:

- must be stored  
- must be retrievable  

Output:

- structural trace  

---

## 3. BOUND

Define the limits of the unit.

Actions:

- select scope  
- isolate relevant structure  

Constraint:

- unit must be finite  
- unit must be separable  

Output:

- bounded structure  

---

## 4. FIX

Freeze the unit.

Actions:

- stop mutation  
- lock structure  

Constraint:

- no overwrite  
- no internal change  

Output:

- fixed unit  

---

## 5. ANCHOR

Expose the unit externally.

Actions:

- assign identifier  
- publish reference  

Allowed anchors:

- repository  
- hash  
- link  

Constraint:

- must be accessible  

Output:

- anchored artifact  

---

## TERMINATION

If any step fails:

→ stop sequence
  
→ do not produce artifact  

---

## RESULT

Artifact ready for:

- use  
- transfer  
- verification