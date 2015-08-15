The internal architecture of Harmony follows the [pipeline pattern](https://en.wikipedia.org/wiki/Pipeline_(software)), and is composed of the following parts:

  + **Lexer**: it reads the input file and captures all the tokens.
  + **Parser**: it takes all the tokens and builds the abstract syntax tree.
  + **Type checker**: checks the correctness of the specification (correct references, annotations, etc.). It returns an `ApiSpec` record, which contains all the information of the AST, but with a better structure and being easier to manipulate.
  + **Service generator**: it generates a `Service` record, which contains the `ApiSpec` information in a different format so the template system can easily use it.
  + **Output generator**: takes a Service record and a set of templates (and regular files) and compiles the templates to generate the final output. It also

### Pipeline schematic
![Pipeline schematic](https://raw.githubusercontent.com/SantiMunin/harmony/master/wiki/imgs/pipeline.png)
### ApiSpec record
![ApiSpec record](
https://raw.githubusercontent.com/SantiMunin/harmony/master/wiki/imgs/apispec.png)
### Service record
![Service record](
https://raw.githubusercontent.com/SantiMunin/harmony/master/wiki/imgs/service.png)