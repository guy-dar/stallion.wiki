### Code
* **Asynchronity**: Make sure that the code is as asynchronous as possible. 
* **Code review**: Scan code for bugs. 
* **Code style**: Fix deviations from PDF.js code style.
* ** Code organization**: Make informed choices regarding function placement (e.g., whether HeuristicsHelper should be a class, or just a bunch of functions). 
* **jQuery**:Consider alleviating jQuery support depending on the performance and compatability penalty that it incurs.
* **Documentation**: Add documentation to code.
* **Code seperation**: Make Stallion code as separate as possible from PDF.js code.

### Heuristics 
* **New methods**: Consider new methods for heristics-based decisions.
* **Sharing between pages**: Find natural ways to share heuristics between different pages by propagating them to a document heurisitics object.
* **Asynchronous flow**: Making the decisions on-the-fly rather than making the user wait on them to be resolved.
* **Selection heuristics**: Improving resolution of selected text to its type, based on content, environment, location on the page and other metrics.
* **Document partitioning**: Resolve document functional parts (sections, figures, theorems, tables, etc.) and general properties (column width, font sizes and so forth).
* **Visual peeking heuristics**: Given a functional part to view in the peek box, choose the right surrounding part to present, and the scale in which it will be shown, compromising between peek box size and the peeked location readability.
