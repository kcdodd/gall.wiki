Gall is a toy programming language, and meant to be different.

A gall program is a single expression written in postfix notation, and evaluated from left to right, top to bottom. The language is made of elementary operators (reference, dereference, new-list, concatenate-list, compose, evaluate, and import) as well as the function context (parenthesis) and literals for strings, numbers, boolean, and the empty list (void).

Conditional structures are created by storing functions within the reference or list data-structures, while iteration can be performed by recursion.