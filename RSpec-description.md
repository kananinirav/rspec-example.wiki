## Welcome to the RSpec-example wiki!

**How to write RSpec.** 

The first block is described as (RSpec.describe)

Example
```ruby
RSpec.describe Card do
  # describle test cases
end
```
The subject is automatically assigned as a new object same as let(if describe not string)

After this block, we can divide our complex code into small blocks using ( describe or context ). 

After this, we can write a test case using it-block.

Example
```ruby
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
```ruby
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
```ruby
let(:first_array) { [1, 2, 3] } # only initialize when required (lazy-loaded)
let!(:second_array) { [4, 5, 6] } # Before each test case initialize same as before block
let(:x) { 1 + 1 }
let(:y) { x + 10 }
```

**Before and after hooks**

Use before and after hooks to execute arbitrary code before and/or after the body of an example is run:
```ruby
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
```ruby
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
**what is described_class?**

If the first argument to an example group is a class, the class is exposed to each example in that example group via the described_class() method.

1. described_class is a default set as describe class ( RSpec.describe Person )
2. if we have a complex test case and if we change the name of the class then we need to change all occurrences
3. so we use described_class class then no need to change in all files only change in RSpec.describe NewClassName
4. dynamically references the class being tested (the one passed as an argument to the top-level describe method).
5. The advantage is that, if the class name changes, the rest of the spec does not have to change.

Example

```ruby
class Person
  attr_reader :name

  def initialize(name)
    @name = name
  end
end

RSpec.describe Person do
  subject { described_class.new('Nirav') }
  let(:user) { described_class.new('Kanani') }

  it 'represent great person' do
    expect(subject.name).to eq('Nirav')
    expect(user.name).to eq('Kanani')
  end
end
```

**What is shared_examples?**

Shared examples let you describe the behavior of classes or modules. When declared, a shared group's content is stored. It is only realized in the context of another example group, which provides any context the shared group needs to run.
It will reduce the duplication of code

Example

```ruby
# frozen_string_literal: true

RSpec.shared_examples 'an object with three element' do
  it 'return the number of items' do
    expect(subject.length).to eq(3)
  end
end

RSpec.describe Array do
  subject { [1, 2, 3] }
  include_examples 'an object with three element'
end

RSpec.describe String do
  subject { 'abc' }
  include_examples 'an object with three element'
end

RSpec.describe Hash do
  subject { { a: 1, b: 2, c: 3 } }
  include_examples 'an object with three element'
end

class CustomObject
  def length
    3
  end
end

RSpec.describe CustomObject do
  subject { described_class.new }
  include_examples 'an object with three element'
end
```

**What is shared_context?**

Use shared_context to define a block that will be evaluated in the context of example groups either locally, using include_context in an example group, or globally using.

Example

```ruby
# frozen_string_literal: true

RSpec.shared_context 'common' do
  before do
    @foods = []
  end

  def some_helper_method
    5
  end

  let(:some_variable) { [1, 2, 3] }
end

RSpec.describe 'first example group' do
  include_context 'common'

  it 'can use outside instance variable' do
    expect(@foods.size).to eq(0)
    @foods << 'curry'
    expect(@foods.size).to eq(1)
  end

  it 'can reuse instance variable across different examples' do
    expect(@foods.size).to eq(0)
  end

  it 'can use shared helper method' do
    expect(some_helper_method).to eq(5)
  end
end

RSpec.describe 'second example in different file' do
  include_context 'common'

  it 'can shared let variable' do
    expect(some_variable).to eq([1, 2, 3])
  end
end
```
