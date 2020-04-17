### Code
* **Asynchronity**: Make sure that the code is as asynchronous as possible. 
* **Code review**: Scan code for bugs. 
* **Code style**: Fix deviations from PDF.js code style.
* **Code organization**: Make informed choices regarding function placement (e.g., whether HeuristicsHelper should be a class, or just a bunch of functions). 
* **jQuery**: Consider alleviating jQuery support depending on the performance and compatibility penalty that it incurs.
* **Documentation**: Add documentation to code.
* **Code seperation**: Make Stallion code as separate as possible from PDF.js code.

### User
* **Browser compatibility**: Checking Stallion on different browsers, including old browsers (only those supported by PDF.js).
* **Verbosity**: Increase Stallion's verbosity especially in failure and non-"happy flow" scenarios (word not found, add loading icon while waiting for responses).
* **Mobile browsers**: Adjusting Stallion for mobile devices
* **User Documentation**: Elaborate more on GitHub Pages for users and Wiki. Expand [FAQ](https://github.com/guyd1995/Stallion/wiki/Frequently-Asked-Questions).
* **Lite Version**: Allow user to switch off certain features (specifically heuristics, probably) to enable smooth experience even with low resources. 


## Design
* **CSS code review**: Check CSS (browser compatibility and "good practice"). Same as with javascript.
* **GitHub Pages design**: Improve design.
* **Peekbox design**: Make peekbox prettier :)
* **Distinct design**(?): Consider if any changes to the overall look and feel of Stallion. I'm inclined to say no.


### Heuristics 
* **New methods**: Consider new methods for heristics-based decisions.
* **Sharing between pages**: Find natural ways to share heuristics between different pages by propagating them to a document heurisitics object.
* **Asynchronous flow**: Making the decisions on-the-fly rather than making the user wait on them to be resolved.
* **Selection heuristics**: Improving resolution of selected text to its type, based on content, environment, location on the page and other metrics.
* **Document partitioning**: Resolve document functional parts (sections, figures, theorems, tables, etc.) and general properties (column width, font sizes and so forth).
* **Visual peeking heuristics**: Given a functional part to view in the peek box, choose the right surrounding part to present, and the scale in which it will be shown, compromising between peek box size and the peeked location readability.

### Functionality
#### Reference Resolution
* **Prefetching reference data**: To enable quicker response upon request from user.
* **Improved resolution**: Currently, there are many mistakes in the resolution of citations (we're using CrossRef's experimental Citation Resolution REST API).
* **Correctness of metadata**: Seems that using OpenCitations' API can resolve this, however it costs another HTTPS request.
* **Metadata presentation**: Show more details and metadata. Consider adding abstract.


