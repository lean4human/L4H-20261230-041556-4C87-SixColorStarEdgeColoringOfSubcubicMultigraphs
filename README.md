# Six colors for star edge coloring of subcubic multigraphs

## Original statement

Does every finite loopless multigraph of maximum degree at most three admit a proper edge coloring with at most six colors in which every path or cycle of four edges receives at least three colors?

## Source or original work

Zdeněk Dvořák, Bojan Mohar and Robert Šámal proposed the bound in 2010. The path and cycle tests follow the independent definition by @datdzrgb. Here the two endpoint maps keep parallel edges distinct.

## Definitions and assumptions

A star edge coloring is proper and forbids bichromatic four-edge paths and four-cycles. Parallel edges count separately. Paths have distinct vertices and cycles have no repeated vertex apart from closure.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Star chromatic index of cubic graphs

https://www.openproblemgarden.org/op/star_chromatic_index_of_cubic_graphs

Paper 6b288bed6794c3ebf5319285 / 6 / root

SHA-256: 23e23b630283800c0b08087437f3789d04e09166bc3708aa6e36e3940b0cbc15

Open Problem Garden 37271, highlighted question on six colors

Question Is it true that for every (sub)cubic graph $ G $, we have $ \chi_s'(G) \le 6 $?
