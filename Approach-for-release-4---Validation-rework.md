## Current plan/approach:
1. [x] Implement copy constructors on the model objects (Issue [#156](https://github.com/frizbog/gedcom4j/issues/156))
1. [x] Make a new AutoRepair tracking class of some sort ([#139](https://github.com/frizbog/gedcom4j/issues/139))
1. [x] Make a new version of GedcomValidationFinding (Issues [#135](https://github.com/frizbog/gedcom4j/issues/135), [#136](https://github.com/frizbog/gedcom4j/issues/136), [#137](https://github.com/frizbog/gedcom4j/issues/137), [#154](https://github.com/frizbog/gedcom4j/issues/154), and [#155](https://github.com/frizbog/gedcom4j/issues/155))
1. [ ] Make a mechanism for registering a callback class to get whether or not to auto-repair errors (Issue [#133](https://github.com/frizbog/gedcom4j/issues/133) - tie to Issue [#154](https://github.com/frizbog/gedcom4j/issues/154) for codes)
  - [ ] Need to decide whether to tie to repairs of a specific code, on a specific class, or the combination
1. [ ] Revise existing validation classes (with a critical eye towards initialization of collections, pre-v3.0.0)
1. [ ] Begin copying analyzers from gedantic into validators in gedcom4j
