# DFA Minimization – Interactive Automata Theory Project

## Run
1. Extract the ZIP file.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. The sample DFA is loaded automatically. Click **Minimize DFA**.
4. Try strings such as `01`, `11`, `001`, or `101`.
5. Change the DFA fields to test your own deterministic finite automaton.

No installation, internet connection, Python, or server is required.

## Algorithm
This project uses partition refinement:
- Find states reachable from the initial state.
- Initially partition reachable states into final and non-final sets.
- Repeatedly split a group when its states transition to different current partitions for any input symbol.
- Stop when no further split is possible.
- Merge the states in each final partition.

## Input format
Transitions must be one per line: `source,symbol,destination`.
The DFA must be complete: every state needs exactly one transition for every alphabet symbol.

## Project scope
Educational demonstration of DFA minimization, equivalent-state grouping, transition tables, and language acceptance testing.
