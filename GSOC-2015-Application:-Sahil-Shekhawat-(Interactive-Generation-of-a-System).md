* **Name:** Sahil Shekhawat

* **University:** Indraprastha Institute of Information Technology Delhi, India

* **Email:** sahilshekhawat01@gmail.com

* **GitHub username:** sahilshekhawat

## Bio

## Programming Background

# The Project
## Overview
Develop GUI based tool for creating multi-body models. This would include a 2D and/or 3D drag-n-drop workspace where you can add in basic bodies, add kinematic constraints, and apply forces. This interactive work would generate SymPy Mechanics code on the fly and thus the equations of motion. If the code output or NDSolve functionality is available, the visualization could even be animated in the same interactive workspace. The commerical product Working Model has features similar to this.

## Implementation

## Timeline
### Community Bonding Period
### Week 1
### Week 2
### Week 3
### Week 4
### Week 5
### Week 6
### Midterm Evaluation
### Week 7
### Week 8
### Week 9
### Week 10
### Week 11
### Week 12
### Week 13
### Final Evaluation
### After GSoc


## Patch Requirement
I have submitted several PRs to Sympy, Sympy Gamma and helped with pydy's new theme.<br>
**Merged:**

- [PR 8898](https://github.com/sympy/sympy/pull/8898):

  This was to fix issue [#8678](https://github.com/sympy/sympy/issues/8678), which was to fix inconsistent behaviour of ``isBoolean``.

- [PR 7303](https://github.com/sympy/sympy/pull/7303):

  The issue was that ``count_ops`` was not working with logical operations. Fixed that by creating a binary tree and adding support for logical operations. It fixed issue [#7010](https://github.com/sympy/sympy/issues/7010)

- [PR 33](https://github.com/sympy/sympy_gamma/pull/33):

  Some Frontend UI fixes to Sympy Gamma.

- [PR 39](https://github.com/sympy/sympy_gamma/pull/39):
  
  This was to fix issue [#37](https://github.com/sympy/sympy_gamma/issues/37) in Sympy Gamma. This fixed errors in ``satisfiable`` in Gamma.
  
- [PR 47](https://github.com/sympy/sympy_gamma/pull/47):

  Fixed browser compatibility issues in Sympy Gamma. Some features were not working with Firefox. 

**unmerged**
- [PR 8897](https://github.com/sympy/sympy/pull/8897):

  It has fixed [#8687](https://github.com/sympy/sympy/issues/8786), which is to not define ``euler function`` for negative numbers.

- [PR 32](https://github.com/sympy/sympy_gamma/pull/32):

  This is a big PR. It adds support for converting sympy Gamma's results to ipython notebook. It works perfectly but there is a search for a better patch, Thus, its still open although it is mergeable.

- [PR 11](https://github.com/pydy/pydy.github.io.src/pull/11)

  This is to create a custom sphinx theme for pydy.org. It is coded from scratch and is in the process of reviewing.

## References