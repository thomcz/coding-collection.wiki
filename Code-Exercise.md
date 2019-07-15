- [codekata.com](http://codekata.com/)
- [clean code developer school](https://ccd-school.de/coding-dojo/)
- [code wars](https://www.codewars.com/)
- [tdd as if you meant it](https://github.com/sf105/tdd-as-if-you-meant-it)
   - Write one new test: The _smallest you can think of_ that seems to
  point in the direction of a solution.
   - Watch it fail
   - Make the test pass by writing the least implementation code you can
  _in the test method_
   - Refactor as required. To create new structure that's not test code, 
  apply these steps _very strictly_.
     - _methods_:
         - (preferred) `Extract Method` to create a new method in the test class
         - (if necessary) Move code into an existing method
     - _types_:
         - create classes only to provide a destination for `Move Method`. 
         - Populate classes by moving definitions from tests, not the other way round.
   - The person not typing makes sure that these rules are being followed _exactly_.
