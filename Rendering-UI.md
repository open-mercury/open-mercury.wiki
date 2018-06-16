
## Original Notes

The discussion led to a question over how to render UI. The traditional method would be to use something like jQuery and templates. The template would be rendered into a single page at load time, and then Javascript would be used to manipulate the contents of individual DOM elements when a database change was received. The primary advantage to this implementation is that it is simple to use, understand, and requires only proven libraries with long term support. The primary disadvantage is that it makes managing state difficult as classes are added/removed from elements, html attributes modified etc. The code will feel clunky and prone to state errors.

The modern method would be to use a virtual DOM and components using a framework such as React or Inferno. A virtual DOM stores a representation of the HTML page in Javascript. When changes are made to the virtual DOM the new state is “diffed” with previous state, and the delta is applied to the HTML on the page. The primary advantage to this implementation is that makes programming UIs easier, and handles complex state manipulation consistently. UIs would likely be less prone to bugs, and overall the client code would be much cleaner, and likely perform better. The primary disadvantage is the introduction of complex Javascript frameworks and build tools into the project. These dependencies will complicate the development process, and take over significant parts of the program. It is questionable whether the dependencies and build tools associated with these libraries have long term support.



