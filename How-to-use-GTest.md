## File requirements

A GTest file requires a handful of things.

the first step is a namespace without a name and the GTest include.

```cpp
#include <gtest/gtest.h>

namespace
{
}
```

After this, you can add your tests within this namespace.

```cpp
#include <gtest/gtest.h>

namespace
{

  TEST(TestGroupName, TestName)
  {
    ASSERT_EQ(1, 1);
  }

}
```

## Making tests

As shown in the example file, creating a test using GTest is fairly simple.

You can use `TEST` or `TEST_F` to define your tests. The difference is that `TEST_F` uses so-called `fixtures`.

Within these tests, you can use 'commands' such as `ASSERT_EQ(,)` or `EXPECT_EQ(,)` (and a lot more) to check if values are what you expect them to be.

## Fixtures

Fixtures allow you to repeatedly run code before and/or after a test. One use case would be a test file where you constantly have to create an object of a certain class.

To use fixtures you need to add this to your source file:

```cpp
class FixtureClassName : public ::testing::Test
{
protected:
  virtual void SetUp()
  {       
  }

  virtual void TearDown()
  { 
  }
};
```

Within each method, you can whatever logic you want.

## File example

```cpp
#include <gtest/gtest.h>

namespace
{

class FixtureClassName : public ::testing::Test
{
protected:
  virtual void SetUp()
  {
  }

  virtual void TearDown()
  {
  }
};

TEST(TestGroupName, TestName)
{
  ASSERT_EQ(1, 1);
}

}
```

