## Transformations

<table><tr>
<td><b>art</b></td>
<td><b>Meld</b></td>
</tr>
<tr><td>

```C++
class Squarer : public SharedProducer {
public:
  Squarer(ParameterSet const& pset, ProcessingFrame const&) 
    : SharedProducer{pset} 
    , token_{consumes<int>("number"}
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

## Transformations with summaries

### Single-threaded

<table><tr>
<td><b>art</b></td>
<td><b>Meld</b></td>
</tr>
<tr><td>

```C++
class Squarer : public EDProducer {
public:
  Squarer(ParameterSet const& pset) 
    : EDProducer{pset} 
    , token_{consumes<int>("number"}
  {
    produces<int>("squared_number");
  }

  void produce(Event& e) override 
  { 
    auto number = e.getProduct(token_);
    auto result = make_shared<int>(number * number);
    e.put(move(result), "squared_number"); 
    ++processed_numbers_;
  }

  void endSubRun(SubRun& sr) override
  {
     spdlog::info("Processed {} numbers for subrun {}", 
                  processed_numbers_,
                  sr.id());
     processed_numbers_ = {};
  }

private:
  ProductToken<int> token_;
  std::size_t processed_numbers_{};
};

DEFINE_ART_MODULE(Squarer)
```
</td><td>

```C++
int square(int number) 
{
  return number * number;
}

void count_squared_numbers(int& count, 
                           int /*squared_number*/) 
{
  return ++count;
}

void print(meld::handle<int> total_count) 
{
  spdlog::info("Processed {} numbers for subrun {}", 
               *total_count,
               total_count.id());
}

DEFINE_MODULE(m) {
  m.declare_transform(square)
      .concurrency(unlimited)
      .react_to("number")
      .output("squared_number");
  m.declare_reduction(n_counts, 0)
      .over("subrun")
      .concurrency(serial)
      .react_to("squared_number")
      .output(temporary("result"));
  m.declare_monitor(print)
      .concurrency(unlimited)
      .react_to("result");
}
```
</td>
</tr>