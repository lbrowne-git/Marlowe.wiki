## Marlowe
Marlowe is a language processing system with a primarily (yet minimal) implementation of the C# programming language.

This application was built whilst abiding by [SOLID principles of design](https://en.wikipedia.org/wiki/SOLID) thus providing a modular architecture that can be very easily extended. 

The extent of this modularity can be seen through using the [packaged release of Marlowe](https://github.com/lbrowne-git/Marlowe/pkgs/nuget/Marlowe) which offers all of the libraries of this application to be extended by anyone, to learn more about this read the Marlowe Architecture Page.

## Is Marlowe For You?
While this is a project that I will be continuously working this a very minimal implementation of the C# programming language. If you want to know quickly if this is something that you can use here is what Marlowe **can** do:
it is able to:
* Execute C# source code by specify a directory.
* Display a Symbol Table of class details.
* Offers a complex and verbose logging system.
* Store Variable and Method in a Symbol Table and then:
    - Modify these variables as they are being  referenced within in the source code.
    - Execute methods as they are being referenced within the source code
    - Create Dynamic objects out of these classes.
* Perform all mathematical operations. (+,- , /, *. %)
* Perform all logical operations.     (==, !=, >=, <=)
* Handle conditional expressions.
* Handle referencing to multiple local namespaces.
* Capable of handling System library references.

I hope to address many of these issues soon as much of these features are present but are just buggy. Marlowe **cannot**:
* Handle any object declaration relating to arrays or any collections types.
* Handle complex conditional expressions (switches, for, for each) 
* Make use of the *this* keyword to call objects.
* Capable of executing LINQ or Lambda expressions. 
* Navigate Error Flow Control (try, catch, finally)
    - The persistent error catcher should allow for continuous running however.
* Build using the XML of _.csproj_ and _sln_ files.
* This subsequently means that Marlowe is not capable of managing dependencies.
