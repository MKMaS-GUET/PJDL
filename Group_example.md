# Group-Based Join Algorithm: Logical Execution Trace

This is not a good example but demonstrates the basic algorithm.

**Objective:** Compute the natural join of relations  using the Leapfrog Triejoin (WCOJ) by group.
**Variable Order:** a, b, c, d

---

## 1. Input Data & Schemas

The following represents the data in the relations.

* **R (a, d):** `{ (2,1), (2,4), (2,5), (3,6), (3,7), (4,3), (5,4) }`
* **S (a, c, d):** `{ (1,2,2), (2,2,7), (2,3,5), (2,4,4), (3,5,6), (3,5,7), (5,4,1), (5,7,4) }`
* **T (a, b, d):** `{ (2,1,4), (2,4,5), (3,3,6), (3,5,7), (5,3,4), (5,7,6), (8,5,1) }`
* **U (b, c, d):** `{ (2,4,4), (2,5,6), (3,3,5), (3,5,6), (5,5,7), (6,2,2), (6,5,1), (7,2,6), (8,2,7) }`

![](./imgs/example_1.png)

---

## 2. Step-by-Step Logic

The algorithm processes one variable at a time, finding the **intersection** of all relations that contain that variable. If an intersection is empty, that branch is immediately "pruned" (removed), preventing unnecessary work.

### Stage 1: Variable *a*

**Logic:**

1. **Grouping:** We look for relations that contain variable  a.
   * **Involved:**  **R, S, T**(all start with a).


2. **Intersection:** We calculate the intersection of the root keys (values of ) for a.(only one group)

   * R.a = {2, 3, 4, 5}

   * S.a = {1, 2, 3, 5}

   * T.a = {2, 3, 5, 8}


3. **Calculation:**
   * {2,3,4,5}  ∩ {1,2,3,5} ∩ {2,3,5,8} = {**2, 3, 5**}


**Result:**

- **Active Paths:** a=2, a=3, a=5

- **Pruned:**  a=1, a=4, a=8

![](./imgs/example_2.png)

---

### Stage 2: Variable *b*

**Logic:**

1. **Grouping:** We look for relations that contain variable b.
   * **Involved:**  **T** (depends on a) and **U** (starts with b).


2. **Intersection:** For every *active* a from Stage 1, we intersect the children of T (values of b) with the roots of U (values of b).(2 groups)

   - U.b = {2, 3, 5, 6, 7, 8}

   - T.b = {1, 4} ∪ {3, 5} ∪{3, 7}

3. **Calculation:**


   - U.b ∩ T.b = {**3, 5, 7**}

**Result:**

- **Active Paths:** a ∈ {3, 5} and b ∈ {3, 5, 7}

- **Pruned:**  a = 2, b = 1, b = 4, b = 2, b = 6, b = 8

![](./imgs/example_3.png)

---

### Stage 3: Variable *c*

**Logic:**

1. **Grouping:** We look for relations that contain variable c.
   * **Involved:**  **S** , **U** 


2. **Intersection:** We verify if S.c (children of active a) matches U.c (children of active b). (only one group)

   - S.c = {5, 4} ∪ {7}

   - T.c = {3, 5} ∪ {5} ∪{2}

3. **Calculation:**


   - S.c ∩ T.c = {**5**}

**Result:**

- **Active Paths:** a ∈ {3} and b ∈ {3, 5} and c ∈ {5}

- **Pruned:**  a = 5, b = 7, c = 4, c = 7, c = 3, c = 2

![](./imgs/example_4.png)

---

### Stage 4: Variable *d* (final join)

**Logic:**

1. **Grouping:** We look for relations that contain variable c.
   * **Involved:**  **R, S, T, U** 


2. **Intersection:** We calculate the intersection of the leaf nodes (variable d) for all relations based on the surviving paths.(only one group)
   - R.d = {6, 7}
   - S.d = {6, 7}
   - T.d = {6, 7}
   - U.d = {6, 7}
3. **Calculation:**

   - {6, 7}

**Result:**

- **Active Paths:** a ∈ {3} and b ∈ {3, 5} and c ∈ {5} and d ∈ {6, 7}

- **Pruned:**  a = 5, b = 7, c = 4, c = 7, c = 3, c = 2

![](./imgs/example_5.png)

---

## 3. Final Summary

**Final Join Results:**

| a | b | c | d |
| --- | --- | --- | --- |
| 3 | 3 | 5 | 6 |
| 3 | 5 | 5 | 7 |