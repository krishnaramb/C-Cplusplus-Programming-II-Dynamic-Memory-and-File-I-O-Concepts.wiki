* what is the difference between `size_t` and `unsigned int`. For more info please read http://web.archive.org/web/20140828142605/http://www.codeproject.com/Articles/60082/About-size_t-and-ptrdiff_t
* how to determine the no of bits being used for any data type (eg. unsigned int)
* how to accomplish rotation of number without using loop? HINT ( Use to shift operations)
* Understand what cerr object is? How the operating system takes the flush value that is written in cerr?
https://www.programiz.com/cpp-programming/library-function/iostream/cerr
* Because of the array type decay, entire arrays cannot be passed to or returned from functions by simply passing or returning their names. **Now, tell me any other alternative method which makes this possible?**
 ```C++
 //The Intuitive way
 const int DIM0 = 2, DIM1 = 3, DIM2 = 4;
 int test[DIM0][DIM1][DIM2], index0, index1, index2;

  //output all elements; Note you need to know the dimension to print them here
  for (index0 = 0; index0 < DIM0; ++index0)
    for (index1 = 0; index1 < DIM0; ++index1)
        for (index2 = 0; index2 < DIM0; ++index2)
          cout << test[index0][index1][index2]<<'\n';

 ```


```C++
    const int DIM0 = 2, DIM1 = 3, DIM2 = 4;
    int test[DIM0][DIM1][DIM2], *pointer;

//First approach
    for (pointer = (int *)test; pointer < (int *)test + DIM0*DIM1*DIM2; ++ponter)
      cout << *pointer <<"\n";

//second approach
    for (pointer = (int *)test; pointer < (int*) &test[DIM0-1][DIM1-1][DIM2]; ++pointer
      cout << *pointer <<"\n";

//Best Solution
  for (pointer = (int*)test; pointer < (int *)(&test +1); ++pointers)
      cout <<*pointers<<"\n";


```
