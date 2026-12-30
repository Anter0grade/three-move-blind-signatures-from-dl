The first implementation of a three-move, pairing-free blind signature scheme with provable security based only on the Discrete Logarithm assumption.

>based on the research paper: https://opencryptology.org/2026/2309.pdf

Why is this significant ?
- It's efficient, only using three communication moves between the signer & the user.

- It relies on the hardness of the discrete logarithm problem, rather than stronger assumption (like Decisional Diffie-Hellman).

- It achieves unforgeability, including agisnst conncurent signing sessions, while also achieving statistical blindness & supporting partial blindness.




