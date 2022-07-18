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

**How to display custom error message**
Example
```
it 'has a custom error message' do
  user.user_name = 'nirav'
  comparison = 'kanani'
  expect(user.user_name).to eq(comparison), "Hey, I expected #{comparison} but I got #{card.suit} instead!"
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

# call before each test case
before do
  @user = User.new('Nirav', 'Kanani')
end
```

**What is the subject?**

1. Implicitly defined subject
  If the first argument to an example group is a class, an instance of that class is exposed to each example in that example group via the subject method.
2. Explicit Subject
  Use the subject in the group scope to explicitly define the value that is returned by the subject method in the example scope.
3. One-liner syntax
  RSpec supports a one-liner syntax for setting an expectation on the subject. RSpec will give the examples a doc string that is auto-generated from the matcher used in the example. 

Example
```
# 1. Implicitly defined subject
# An instance of the class under test.
RSpec.describe Hash do
  # let(:my_hash) { {} }

  it 'should start off empty' do
    expect(subject.length).to eq(0)
    subject[:some_key] = 'kanani'
    expect(subject.length).to eq(1)
  end
end

# 2. Explicit Subject

RSpec.describe Hash do
  # you can give alias name to subject like below
  # default subject is Hash object.
  # subject { { a: 1, b: 2 } }
  subject(:initial_hash) do
    { a: 1, b: 2 }
  end

  it 'has two key-value pairs' do
    expect(subject.length).to eq(2)
    expect(initial_hash.length).to eq(2) # alias name
  end
end

# 3. One-liner syntax

RSpec.describe Array do
  describe 'when first created' do
    it { should be_empty }
    # or
    it { is_expected.to be_empty }
  end
end
```