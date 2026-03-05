# Gaurav's Proof of the Law of Sines

## Diagram

![Triangle with altitudes](Picsart_26-03-05_18-45-59-847.png)

In this diagram:  
- \(BC = a\)  
- \(CA = b\)  
- \(AB = c\)  
- \(AE\) is an altitude from \(A\) to \(BC\)  
- \(BD\) is an altitude from \(B\) to \(AC\)

---

## Theorem (Law of Sines)

For any triangle \(ABC\):

\[
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}
\]

where  
\(a = BC\), \(b = CA\), \(c = AB\).

---

## Construction

Consider triangle \(ABC\).  
Let  
\[
BC = a,\quad CA = b,\quad AB = c.
\]  
Draw altitude \(AE\) from vertex \(A\) to side \(BC\).  
Let \(AE = h\).  
Also draw altitude \(BD\) from vertex \(B\) to side \(AC\).

---

## Proof

### Step 1
In right triangle \(ABE\):
\[
\sin B = \frac{AE}{AB} = \frac{h}{c}
\]
Therefore  
\[
h = c \sin B.
\]

### Step 2
In right triangle \(ACE\):
\[
\sin C = \frac{AE}{AC} = \frac{h}{b}
\]
Therefore  
\[
h = b \sin C.
\]

### Step 3
Since both expressions equal \(h\):
\[
c \sin B = b \sin C
\]
Dividing both sides by \(\sin B \sin C\):
\[
\frac{c}{\sin C} = \frac{b}{\sin B}.
\]

### Step 4
Using altitude \(BD\):  
From right triangle \(ABD\):
\[
\sin A = \frac{BD}{AB} = \frac{BD}{c} \quad \Rightarrow \quad BD = c \sin A.
\]
From right triangle \(CBD\):
\[
\sin C = \frac{BD}{BC} = \frac{BD}{a} \quad \Rightarrow \quad BD = a \sin C.
\]
Equating the two expressions for \(BD\):
\[
c \sin A = a \sin C \quad \Rightarrow \quad \frac{a}{\sin A} = \frac{c}{\sin C}.
\]

Combining with Step 3:
\[
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}.
\]

---

## Final Result

\[
\boxed{\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}}
\]

Hence, the Law of Sines is proved.

---

**Author**  
Gaurav
```
