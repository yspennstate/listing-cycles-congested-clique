# Listing cycles in the congested clique

Yitzchak Shmalo, Einstein Institute of Mathematics and the Rachel and Selim Benin School of Computer Science and
Engineering, The Hebrew University of Jerusalem.

Zenodo: https://doi.org/10.5281/zenodo.24749758

In the congested clique with b-bit messages, listing every simple p-cycle of an n-vertex input graph, for a fixed
p >= 4, takes Theta_p(1 + n^(1-2/p)/b) rounds, for deterministic algorithms, for randomized algorithms that succeed
with probability 2/3, and for expected rounds. With b = Theta(log n) the partition algorithm of Dolev, Lenzen and
Peled is therefore optimal for cycles. The lower bound combines the counting argument of Izumi and Le Gall and of
Fischer, Gonen, Kuhn and Oshman with Rivin's bound (2m)^(p/2)/(2p) on the number of p-cycles in a graph with m
edges. Planting the random graph on part of the vertex set gives Omega_p(m/(n^(1+2/p) b)) rounds for inputs with at
most m edges, within a logarithmic factor of the known upper bound when b = Theta(log n). This answers, for the
worst case over n-vertex inputs, a question of Censor-Hillel on the round complexity of cycle listing in the
congested clique.

## Files

- `main.tex`: LaTeX source.
- `main.pdf`: the paper.

The paper uses no code or data.
