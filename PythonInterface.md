## Exposing a Class to Python ##

To be able to use a class in Python, it must be exposed. This is done by [SWIG](http://www.swig.org/), which parses special interface files (extension `.i`) during the build process and creates wrapper code based on these. This wrapper code is compiled and added to a shared library (`_bold.so`), along with all other object files compiled from the C++ source. Finally a Python module is created (in `bold.py`), which can be imported to load all stuff.

To expose a class (here as example `MyClass`, follow these steps:

1.  Create an interface file in the class' directory `myclass.i`
2.  Include this file in the main interface file `swig/boldpy.i` with an include statement like:

        #!c++
        %include "../MyClass/myclass.i"

    Note that all SWIG statements start with a `%`

3.  In the interface file, add the following to have the wrapper code include the class header:

        #!c++
        %{
        #include <MyClass/myclass.hh>
        %}

    Any code surrounded by `%{` and `%}` gets copied verbatim into the wrapper code. Use global include paths, relative to the source root directory.

4.  Define the parts of the class interface that you want to expose in the interface file. Use standard C++ syntax (ANSI C++03, SWIG does not understand C++11), For example, to expose the method `MyClass::foo()`:

        #!c++
        namespace bold
        {
          class MyClass
          {
          public:
            void foo();
          };
        }

    Sometimes it may also work to have SWIG just parse the class' header file directly, by instead saying:

        #!c++
        %include "myclass.hh"

    Note again the use of `%`, not `#`. This has the benefit that any change in the class interface is automatically taken over in the Python module without having to adapt the interface file. However, any C++11 syntax will confuse SWIG, and it may expose a lot of things that are not very useful to expose to Python. So often it is more useful to use the first method.

## Reading Material ##

* [Python Tutorial](http://docs.python.org/3.3/tutorial/)
* [Python Reference](http://docs.python.org/3.3/reference/)
* [NumPy Tutorial](http://wiki.scipy.org/Tentative_NumPy_Tutorial) (Tentative)
* [NumPy Reference](http://docs.scipy.org/doc/numpy/reference/)
