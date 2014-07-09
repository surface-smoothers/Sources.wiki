some reading hints
* A Collection of Well-Known Software Failures
 http://www.kratchanov.net/CE304/Software%20Failures%201.pdf
* "clean code" by  Robert C. Martin
* The Passionate Programmer" by Chad Fowler
* Software Engineering Principles: A Survey and an Analysis (http://dl.acm.org/ft_gateway.cfm?id=1822335)
* Fundamental Principles of Good System Design ( http://www.sie.arizona.edu/sysengr/publishedPapers/GoodDesignPrinciples.pdf )

* "Einführung in die Softwareentwicklung"  (Helmke Höppner Isernhageb )
* The Mythical Man-Month by Brooks
* http://www.joelonsoftware.com/ 
* http://www.joelonsoftware.com/articles/fog0000000043.html
http://www.joelonsoftware.com/articles/fog0000000067.html
* http://www.clean-code-developer.com/The-Grades.ashx
* http://kkovacs.eu/software-project-best-practices-checklist
* http://www.iste.uni-stuttgart.de/se-old/links/links-se/checklisten.html

Remark: best practices are instruments to achieve project goals, e.g. correctness, usability, maintainability, extensiability. They are not an end in itself.

various checklist candidates:

***organization**

* **team skills** ensure that your dev team covers all project-related  qualifications  (e.g. math, software engineering, ...)
* improve focus on one task: (one semester teaching, one semester programming only) to enhance productivity.
* assign the task of writing and extending tests to team newcomers
* use a (public) task tracking system for your todo list (e.g. gitHub)
* do not code if you are exceptionally tired or distracted, since you could make much more mistakes than usual. 
* ( if you are an experienced developer, spend some time for mentoring. If you are a newcomer, look for mentor(s) )
* in a development process it is important to identify the current progress and critical problems. Useful instruments here are communication (in meetings) and appropriate development tools: some issue tracker systems provide related functionality (which ones?)

* suggest reviewers to pass a software enigeering test, ( ask industry for a public available test?); for positions with more responsibilities appropriately additional qualifications should be checked. Motivate by offering higher salary if qualification was confirmed. (No, a university degree (in computer science)  or its abscence does not tell much about qualification ). Eventually hire for leading positions experienced seniour developers from  industry. 
* (estimate costs. Compare with real costs to improve estimation skills. )
* organize a seminar about development-related topics ( https://github.com/surface-smoothers/Sources/wiki/development-related-topics )

***quality**
* in the long run quality pays off in higher development speed. Quality cannot be added later on.
* ** everybodys commits  needs a review** (all humans are prone to make errors)
* **write not only integration/acceptance test, but regression tests for every single function** to avoid most of the time-costly debugging sessions later on . Suggest to use google test for C code testing.
 suggestions for a minimal test: some default examples, some known examples, special cases, some random examples, cover all code branches, some resource-intensive examples. 
* **conservative programming** check method parameters using e.g. 'ASSUME'
* avoid writing tests by comparing string output. (computation strategy or output format may change and the test will became garbage)
* do not use/accept source code which does not match quality standards ( readability, correctness, maintanability, simplicity)

***design:**
* **strive for modular code**
* utilize design patterns ( e.g. strategy pattern )
* avoid the 'not invented here'-syndrom: reuse adequate existing software if possible instead of writing everything from scratch. Do not use/accept source code which does not match quality standards!
Adequate existing software means that the project should be mature and likely active.

* **throw errors in favor of warnings (mistakes should hurt)**
* do not change default behavior of existing interfaces, since changes may trigger a bug
( e.g. see the issue with genus() )
* to improve design, study previous solutions to similar problems 
(the global 'options' flag disaster could probably be avoidable, since the Macsyma team dit hit the same issue before: http://www.cs.berkeley.edu/~fateman/papers/mac82b.pdf )



***coding**
* **dont repeat yourself** plenty of examples/ antipattern..
* **audience** mostly you write code for a community. **Your code must be readable by others** (modular structure, selfdescriptive variable names, ...)
* **do no harm** before  changing something ensure the affected procedures covered by tests. If not, write tests first.
*  eliminating bugs over writing new code (see http://www.joelonsoftware.com/articles/fog0000000043.html)
* **done criteria**  a public method does only exist if it is reasonable tested, reviewed and documented. Otherwise it does not exist by definition. (ideas by agile programming). Do not say you are done if you aren't.
* do not use untrusted code. If there is a doubt about its correctness, test/review it first.
* ** a bugfix needs a test** 
* check out a new approach in a sandbox first instead on existing huge codebase (to save turnaround time)
* avoid Singular references

 