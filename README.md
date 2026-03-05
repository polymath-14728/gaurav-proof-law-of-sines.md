# Gaurav's Proof of the Law of Sines

## Diagram

<p align="center">
  <img src="Picsart_26-03-05_18-45-59-847.png" alt="Triangle with altitudes" width="400">
</p>

In this diagram:  
* **Sides:** $BC = a$, $CA = b$, $AB = c$  
* **Altitudes:** * $AE$ is the altitude from vertex $A$ to side $BC$.
    * $BD$ is the altitude from vertex $B$ to side $AC$.

---

## Theorem (Law of Sines)

For any triangle $ABC$:

$$\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}$$

where $a, b, c$ are the lengths of the sides opposite to angles $A, B, C$ respectively.

---

## Construction

Consider triangle $ABC$ with sides $a, b, c$.
1. Draw altitude **$AE$** (let its length be $h_1$) from vertex $A$ to side $BC$.
2. Draw altitude **$BD$** (let its length be $h_2$) from vertex $B$ to side $AC$.

---

## Proof

### Step 1: Using Altitude $AE$
In the right-angled triangle $\triangle ABE$:
$$\sin B = \frac{AE}{AB} = \frac{h_1}{c} \implies h_1 = c \sin B$$

In the right-angled triangle $\triangle ACE$:
$$\sin C = \frac{AE}{AC} = \frac{h_1}{b} \implies h_1 = b \sin C$$

### Step 2: Equating the expressions
Since both expressions equal $h_1$:
$$c \sin B = b \sin C$$
Dividing both sides by $\sin B \sin C$:
$$\frac{b}{\sin B} = \frac{c}{\sin C} \quad \dots \text{(Eq. 1)}$$

### Step 3: Using Altitude $BD$
From right triangle $\triangle ABD$:
$$\sin A = \frac{BD}{AB} = \frac{h_2}{c} \implies h_2 = c \sin A$$

From right triangle $\triangle CBD$:
$$\sin C = \frac{BD}{BC} = \frac{h_2}{a} \implies h_2 = a \sin C$$

Equating the two expressions for $h_2$:
$$c \sin A = a \sin C \implies \frac{a}{\sin A} = \frac{c}{\sin C} \quad \dots \text{(Eq. 2)}$$

---

## Final Result

By combining **(Eq. 1)** and **(Eq. 2)**, we get:

$$\boxed{\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}}$$

**Hence, the Law of Sines is proved.**

---

**Author:** Gaurav
