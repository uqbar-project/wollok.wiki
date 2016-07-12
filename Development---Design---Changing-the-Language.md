# Intro

This is simply a guide based on previous cases where we needed to change the language.
Tries to be a checklist of common errors and tasks you might need to do.
Since the language uses multiple dispatch and visitor pattern there are some tasks that don't naturally arise by compilation errors when you add a new element to the language.
Therefore you need to know which places you need to extend to implement certain concerns for your new element.


* **Grammar:** of course!
* **WollokInterpreterEvaluator:** which has the runtime logic to be executed when the element is evaluated.
* **AbstractVisitor:** to avoid an exception. This class navigates all elements in the model. If your element has nested element, then you must visit them.

Optional:
* **WollokTemplateProposalProvider**: to contribute a template proposal for your element (autocomplete)