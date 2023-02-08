## Transformations

<table><tr>
<td><b>art</b></td>
<td><b>Meld</b></td>
</tr>
<tr><td>

```C++
class Squarer : public SharedProducer {
public:
  MyAccumulator(ParameterSet const& pset,
                ProcessingFrame const&) 
    : SharedProducer{pset} 
    , token_{consumes<int>(pset.get<InputTag>("tag")}
  {
    produces<int>("squared_number");
    async<InEvent>();
  }

  void produce(Event&, ProcessingFrame const&) override 
  { 
    auto number = e.getProduct(token_);
    auto result = make_shared<int>(number * number);
    e.put(move(result), "squared_number"); 
  }

private:
  ProductToken<int> token_;
};

DEFINE_ART_MODULE(Squarer)
```
</td><td>

```C++
int square(int number) 
{
  return number * number;
}

DEFINE_MODULE(m) {
  m.declare_transform(square)
   .concurrency(unlimited)
   .react_to("number")
   .output("squared_number");
}
```
</td></tr></table>

## Reductions

<table><tr>
<td><b>art</b></td>
<td><b>Meld</b></td>
</tr>
<tr><td>

```C++
class MyAccumulator : public art::EDProducer {
public:
  MyAccumulator(ParameterSet const& pset) 
    : EDProducer{pset} 
  {
    produces<int, art::InSubRun>("sum");
  }

  void produce(art::Event&) override 
  { 
    ++counter_; 
  }

  void endSubRun(art::SubRun& sr) override 
  { 
    sr.put(std::make_unique<int>(counter_), "sum"); 
    counter_ = 0;
  }

private:
  int counter_ = 0;
};

DEFINE_ART_MODULE(MyAccumulator)
```
</td><td>

```C++
void accumulate(int& current_count, 
                meld::level_id const&) 
{
  ++current_count;
}

DEFINE_MODULE(m) {
  m.declare_reduction(accumulate, 0)
   .over("subrun")
   .concurrency(serial)
   .react_to("id")
   .output("sum");
}
```
</td></tr></table>