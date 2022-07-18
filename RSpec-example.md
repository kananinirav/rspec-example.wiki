## Welcome to the RSpec-example wiki!

**How to write RSpec.** 

The first block is described as (RSpec.describe)

Example
```
RSpec.describe Card do
  # describle test cases
end
```
The subject is automatically assigned as a new object same as let(if describe not string)

After this block, we can divide our complex code into small blocks using ( describe or context ). 

After this, we can write a test case using it-block.

Example
```
describe 'with even number' do
  it 'should return true' do
    expect(4.even?).to eq(true)
  end
end
--------------- OR ---------------
context 'with even number' do
  it 'should return true' do
    expect(4.even?).to eq(true)
  end
end
```

**What is Let?**

The let method should be called inside an example group. The first argument is the name of a variable to define. The let method is passed a block that computes the value of the variable, and the block will be called if the value of the variable is ever needed. In other words, let variables be lazily evaluated.

(:let) is lazily evaluated and will never be instantiated if you don't call it, while (:let!) is forcefully evaluated before each method call.

Example
```
let(:first_array) { [1, 2, 3] } # only initialize when required (lazy-loaded)
let!(:second_array) { [4, 5, 6] } # Before each test case initialize same as before block
let(:x) { 1 + 1 }
let(:y) { x + 10 }
```

**Before and after hooks**

Use before and after hooks to execute arbitrary code before and/or after the body of an example is run:
```
before(:example) # run before each example
before(:context) # run one time only, before all of the examples in a group

after(:example) # run after each example
after(:context) # run one time only, after all of the examples in a group