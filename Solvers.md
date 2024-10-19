
The main breakththrough is using ID (Iterative Deepening) A-star instead of a simple A-star.

* https://sokoban.dk/wp-content/uploads/2016/02/Timo-Virkkala-Solving-Sokoban-Masters-Thesis.pdf

### YASS

See [YASS solver](./tools/YASS/) directory for details (it is used in this game as a WASM binary).

YASS (Yet Another Sokoban Solver) is a GUI Sokoban with many features.
Works with YASC (Yet Another Socoban Clone). It is truly great and solves 16x10 maps instantly.

* https://sourceforge.net/projects/sokobanyasc

Output notation uses just 8 characters.

* the characters "lurd" (lowercase) indicate the movement of the player to the left, up, right, down.
* the symbols "LURD" (in uppercase) indicate that the player pushes the box left, up, right, down.

### Festival

Festival is a Sokoban solver written by Yaron Shoham. It is based on the novel FESS search algorithm (presented in CoG 2020).
Festival is the first program that solves all 90 levels of the XSokoban benchmark. It's slower than YASS.

* https://festival-solver.site

Also this page has a bunch of solvers, including Prolog Solver Generator (that's really slow):

* https://www.joriswit.nl/sokoban/en/solvers.htm
