## Criteria for incorporating user code into a framework program

Imagine the user has created a function that adds two numbers:

```C++
int add(int i, int j) { return i + j; }
```

_For simplicity, we assume this function has been declared in a header file `add.hpp` and that any code using it include that header file and (possibly) link against the library that provides the function definition._

Now imagine that the user would like to incorporate the `add` function into a framework program.  In order for this to succeed, the user must tell the framework:

1. What function to call
2. When to call it
3. Where to find the data that will serve as input arguments to the function
4. What to do with the data that is created from the user's funtion
5. How concurrent it can be

The difficulty in providing such information depends on the framework—we provide two examples below.

## Using art

The `Adder` class listed below is the _minimum_ amount of code required to use the `add` function as part of an _art_ framework program.  The code has been annotated with comments showing which aspects of the class satisfy the 5 criteria listed above.

```C++
#include "add.hpp"
#include "art/Framework/Core/SharedProducer.h"
#include "fhiclcpp/ParameterSet.h"

class Adder : public art::SharedProducer {
public:
  Adder(fhicl::ParameterSet const& pset, art::ProcessingFrame const&) : 
    SharedProducer{pset},
    i_token{consumes<int>("i")}, // ← 3
    j_token{consumes<int>("j")}  // ← 3
  {
    produces<int>("sum"); // ← 4
    async<art::Event>();  // ← 5
  }

  void produce(art::Event& e, // ← 2
               art::ProcessingFrame const&) override
  {
    auto const sum = add(e.getProduct(i_token), e.getProduct(j_token));
    //                ↑                  ↑                      ↑
    //                1                  3                      3
    e.put(std::make_unique<int>(sum), "sum"); // ← 4
  }
private:
  art::ProductToken<int> i_token;
  art::ProductToken<int> j_token;
};

DEFINE_ART_MODULE(Adder);
```                                                                                                                                                                                                                                           

## Using Meld

```C++
#include "add.hpp"
#include "meld/module.hpp"

DEFINE_MODULE(m) {
  m.declare_transform(add).concurrency(unlimited).input("i", "j").output("sum");
  //                   ↑                   ↑             ↑    ↑            ↑
  //                   1                   5             3    3            4
}
```