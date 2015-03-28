This document describes the core language implemented by the default interpreter implementation. When the first finalized version of Lispel is available, there should also be some extension packages ready for download. These extensions won't be described here, as they aren't part of the core language. The core language roughly resembles the Schame language as described in the R4RS. 

Design Principles

The general idea behind Lispel is to provide a Scheme interpreter which can easily be embedded into (already existing) C++ programs. But it is also possible (just like it is in any other scripting language) to use Lispel as a stand-alone interpreter with some user-supplied extensions.

This basically requires that you can on the one hand add new functions and on the other hand this idea is moved much ahead when the type system itself is extensible. Lispel provides both possibilities. The strict object-oriented implementation of the interpreter revealed, ehm, design flaws in the Scheme language. In R4RS, the types required for a standards compliant implementation are mostly unrelated and hence, most functions can only applied to one specific type.

META: this paragraph is obsolete!
While implementing types based on C++ classes it became obvious that types can be divided into three classes: atomic types (or scalar types), unidirectional sequences (e.g. consed lists) and random access sequences (e.g. vectors). This is no genious idea, it is simply the result of basing the implementation on STL container types and iterators. As both concepts, containers and iterators, are of great practical use and should be familiar to OO-Programmers, I decided to add the concept of iterators to the core language. All builtins that worked on containers in original Lisp or Scheme will operate on iterators in Lispel. Here is a short example:

   > (define aVector #(1 2 3 4))
   > (map display (forward-iterator aVector))
   1 2 3

In R4RS-Scheme map is the only function which can be used to apply a function to a sequence and, even worse, map only works for lists. If you wanted to use similar functionality with vectors, you would have to define a function 'vector-map' on your own. From an OOP-view, this isn't acceptable at all.