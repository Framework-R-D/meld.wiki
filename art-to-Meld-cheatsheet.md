## Transformations

<details>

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
    , token_{consumes<int>(pset.get<InputTag>("input_tag"))}
  {
    produces<int>("squared_number");
    async<InEvent>();
  }

  void produce(Event&, ProcessingFrame const&) override 
  { 
    auto number = e.getProduct(token_);
    auto result = make_unique<int>(number * number);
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

// Option 1
DEFINE_MODULE(m, pset) {
  m.declare_transform(square)
      .concurrency(unlimited)
      .react_to(pset.get<InputTag>("input_tag"))
      .output("squared_number");
}

// Option 2
DEFINE_MODULE(m, pset) {
  m.with(square).and_concurrency(unlimited)
      .transform_each(pset.get<InputTag>("input_tag"))
      .to("squared_number");
}
```
</td></tr></table>
</details>

## Reductions

<details>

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

// Option 1
DEFINE_MODULE(m) {
  m.declare_reduction(accumulate, 0)
      .over("subrun")
      .react_to("id")
      .output("sum");
}

// Option 2
DEFINE_MODULE(m) {
  m.with(accumulate, 0)
      .reduce_all("id")
      .in("run")
      .to("sum");
}
```
</td></tr></table>

</details>

## Transformations with summaries

<details><summary>Single-threaded</summary>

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
    , token_{consumes<int>(pset.get<InputTag>("input_tag"))}
  {
    produces<int>("squared_number");
  }

  void produce(Event& e) override 
  { 
    auto number = e.getProduct(token_);
    auto result = make_unique<int>(number * number);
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
  ++count;
}

void print(meld::handle<int> total_count) 
{
  spdlog::info("Processed {} numbers for subrun {}", 
               *total_count,
               total_count.id());
}

// Option 1
DEFINE_MODULE(m, pset) {
  m.declare_transform(square)
      .react_to(pset.get<InputTag>("input_tag"))
      .output("squared_number");
  m.declare_reduction(count_squared_numbers, 0)
      .over("subrun")
      .react_to("this_module:squared_number")
      .output(temporary("result"));
  m.declare_monitor(print)
      .react_to("this_module:result");

// Option 2
DEFINE_MODULE(m, pset) {
  m.with(square)
      .transform_each(pset.get<InputTag>("input_tag"))
      .to("squared_number");
  m.with(count_squared_numbers, 0)
      .reduce_all("this_module:squared_number")
      .in("subrun")
      .to(temporary("result"));
  m.with(print)
      .monitor_each("this_module:result");
}
```
</td>
</tr>
</table>

</details>

<details><summary>Multi-threaded</summary>

### Multi-threaded

<table><tr>
<td><b>art</b></td>
<td><b>Meld</b></td>
</tr>
<tr><td>

```C++
class Squarer : public SharedProducer {
  using counts_t = 
    tbb::concurrent_hash_map<SubRunID, std::size_t>;
  using accessor = counts_t::accessor;

public:
  Squarer(ParameterSet const& pset, ProcessingFrame const&) 
    : SharedProducer{pset} 
    , token_{consumes<int>(pset.get<InputTag>("input_tag"))}
  {
    produces<int>("squared_number");
    async<InEvent>();
    async<InSubRun>();
  }

  void produce(Event& e, ProcessingFrame const&) override 
  { 
    auto number = e.getProduct(token_);
    auto result = make_shared<int>(number * number);
    e.put(move(result), "squared_number"); 
    if (accessor a; counts_.insert(a, e.subRunID()) {
      ++a->second;
    }
  }

  void endSubRun(SubRun& sr, ProcessingFrame const&) override
  {
     if (accessor a; counts_.find(a, sr.id()) {
       spdlog::info("Processed {} numbers for subrun {}", 
                    a->second(),
                    sr.id());
       counts_.erase(a);
     }
  }

private:
  ProductToken<int> token_;
  counts_t counts_{};
};

DEFINE_ART_MODULE(Squarer)
```
</td><td>

```C++
int square(int number) 
{
  return number * number;
}

void count_squared_numbers(std::atomic<int>& count, 
                           int /*squared_number*/) 
{
  ++count;
}

void print(meld::handle<int> total_count) 
{
  spdlog::info("Processed {} numbers for subrun {}", 
               *total_count,
               total_count.id());
}

// Option 1
DEFINE_MODULE(m, pset) {
  m.declare_transform(square)
      .concurrency(unlimited)
      .react_to(pset.get<InputTag>("input_tag"))
      .output("squared_number");
  m.declare_reduction(count_squared_numbers, 0)
      .over("subrun")
      .concurrency(unlimited)
      .react_to("this_module:squared_number")
      .output(temporary("result"));
  m.declare_monitor(print)
      .concurrency(unlimited)
      .react_to("this_module:result");
}

// Option 2
DEFINE_MODULE(m, pset) {
  m.with(square).and_concurrency(unlimited)
      .transform_each(pset.get<InputTag>("input_tag"))
      .to("squared_number");
  m.with(count_squared_numbers, 0).and_concurrency(unlimited)
      .reduce_all("this_module:squared_number")
      .in("subrun")
      .to(temporary("result"));
  m.with(print).and_concurrency(unlimited)
      .monitor_each("this_module:result");
}
```
</td>
</tr>

</details>