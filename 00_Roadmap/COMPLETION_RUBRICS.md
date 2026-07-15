# Completion rubrics

Initialization date: 2026-07-15.

No topic is complete until there is evidence in the topic file, session logs, and progress register.

## Theory rubric

A topic is theory-complete when the learner can:

- state definitions with domains, quantifiers, and notation;
- state the main theorems with hypotheses and conclusions;
- explain why each hypothesis matters or give a counterexample when it fails;
- reproduce core derivations without hidden algebraic steps;
- separate intuition, proof idea, and proof;
- connect the topic to prerequisites and dependent topics;
- identify at least three common misconceptions.

## Problem-solving rubric

A topic is problem-solving-complete when the learner can:

- solve standard examples without looking up procedures;
- solve variant problems that change assumptions or notation;
- choose a method and justify why alternatives are worse;
- check dimensions, boundary cases, and limiting cases;
- estimate error or complexity when relevant;
- maintain an error log and repair repeated mistake patterns;
- complete a timed mixed problem set at the required exam level.

## Implementation rubric

A topic is implementation-complete when applicable and when the learner can:

- translate the method into clear C# code without hiding the mathematics;
- state preconditions, postconditions, stopping criteria, and failure modes;
- write unit tests for known examples;
- write invariant, property, or reference-comparison tests where appropriate;
- discuss floating-point behavior, conditioning, stability, and convergence;
- run at least one experiment that demonstrates both success and failure behavior;
- record complexity and memory use.

## Oral-examination rubric

A topic is oral-exam-complete when the learner can:

- answer definitions immediately and precisely;
- derive central formulas aloud while naming assumptions;
- explain geometric, numerical, and algorithmic meaning where applicable;
- handle examiner interruptions and changed hypotheses;
- give examples and counterexamples;
- compare related methods;
- recover from a minor mistake without collapsing the argument.

## Status thresholds

| Status | Minimum evidence |
|---|---|
| Reconnaissance | Topic objective, prerequisites, source candidates, diagnostic questions. |
| Learning | Theory notes, worked examples, and active open questions. |
| Practicing | Problem set attempts, implementation tasks if applicable, and error log. |
| Consolidating | Mixed review, corrected misconceptions, oral answer draft. |
| Exam-ready | Passed written and oral rubric under timed or examiner-style conditions. |
| Research-ready | Exam-ready plus source map, reproducible experiment, and realistic research-context note. |

## Block-specific readiness

### Numerical methods

Numerical-method readiness requires:

- local truncation error, global error, roundoff error, residual error, forward error, and backward error to be distinguished when relevant;
- consistency, stability, and convergence hypotheses to be stated for difference schemes;
- conditioning examples for linear systems and approximation problems;
- at least one failure or boundary case for each major method family;
- oral ability to explain why an algorithm converges or why the theorem does not apply.

### Mathematical modeling

Mathematical-modeling readiness requires:

- variables, parameters, domains, units, and assumptions;
- model class: algebraic, ODE, PDE, optimization, stochastic, automata, Markov, or game model as applicable;
- dimensional or scale consistency;
- validation plan: data, limiting cases, qualitative behavior, or sensitivity;
- interpretation of results and known model limitations.

### Computer software

Computer-software readiness requires:

- conceptual answers for OS processes, interrupts, compilers, interpreters, linking/loading, OOP, parallel programming, databases, and verification;
- complexity and data-structure awareness when algorithms or systems are discussed;
- distinction between source code, object code, executable, runtime, interface, and database representation;
- ability to discuss testing, debugging, and verification beyond "try examples";
- language-neutral explanations, with implementation examples used only when helpful.
