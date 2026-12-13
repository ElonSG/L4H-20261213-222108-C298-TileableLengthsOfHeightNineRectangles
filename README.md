# Tileable lengths of height nine rectangles

## Original statement

For height $9$, allowed square sizes $\{2,3,5\}$ give exactly the nonnegative combinations of $3,10$. Allowing size $7$ as well gives exactly the nonnegative combinations of $3,10,14$.

## Source or original work

Omer Tal, Which Integer Rectangles Require a Square of Side Length Seven, arXiv 2612.02855 version one, 1 December 2026.

## Definitions and assumptions

A tiling is a finite set of axis-parallel squares with integer side lengths, contained in the rectangle. Each point of the half-open rectangle belongs to exactly one half-open square. The model allows real corner coordinates. Along any horizontal or vertical line avoiding tile vertices, successive tile widths or heights are integers, so the relevant tile coordinates are integers.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Which Integer Rectangles Require a Square of Side Length Seven?

https://arxiv.org/pdf/2612.02855v1

File SHA-256: 6a0739869a7cd17657e3537043bcf49b73a35c8f9db98b68014c9a62aece398b

Section 2.2, the two attainable-length semigroups, page 3

$L_{9}(\{2,3,5\})=\langle 3,10\rangle\qquad\text{and}\qquad L_{9}(\{2,3,5,7\})=\langle 3,10,14\rangle.$
