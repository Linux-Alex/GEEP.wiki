# Unit Testing in GEEP Framework

## Overview
The GEEP framework uses Google Test (gtest) for unit testing, with specialized CUDA-enabled tests for GPU functionality. This document covers:

1. Test architecture
2. Writing new tests
3. Running tests
4. Test examples
5. Best practices

# Test Architecture

## Key Components

```
src/tests/
├── main_test.cpp # Test runner
├── SymbolicRegressionGPUTest.h # Test fixture
└── SymbolicRegressionGPUTest.cu # CUDA test cases
```


## Test Fixture (`SymbolicRegressionGPUTest.h`)
```cpp
class SymbolicRegressionGPUTest : public ::testing::Test {
protected:
    void SetUp() override {
        // Initialize CUDA managed memory
        cudaMallocManaged(&d_nodes, population * max_nodes * sizeof(int));
        // ... other allocations
    }
    
    void TearDown() override {
        // Free CUDA memory
        cudaFree(d_nodes);
        // ... other deallocations
    }
    
    // Test parameters
    size_t num_targets, population;
    int max_nodes;
    // Device pointers
    float *d_target_data, *d_target_values;
    int *d_nodes;
    // ... other members
};
```

# Writing New Tests

## Basic Structure

```cpp
TEST_F(SymbolicRegressionGPUTest, TestName) {
    // 1. Setup test data
    int nodes[] = {2, 0, 1}; // Example expression tree
    float values[] = {0.0f, 0.0f, 2.0f};
    
    // 2. Copy to device
    memcpy(d_nodes, nodes, sizeof(nodes));
    
    // 3. Run kernel
    gpuEvaluateKernel<<<grid, block>>>(...);
    cudaDeviceSynchronize();
    
    // 4. Verify results
    EXPECT_NEAR(d_fitnesses[0], expected_value, tolerance);
}
```

## Test Types

1. **Basic Expression Tests:**
    - Linear expressions (`x + 2`)
    - Constant expressions (`5`)
    - Variable-only expressions (`x`)
2. **Complex Expression Tests:**
    - Nested operations (`(x + (x * (2 / 3)))`)
    - Mixed operations (`(((2 / 3) * x) + x)`)
3. **Edge Cases:**
    - Empty trees
    - Maximum depth trees
    - Division by zero handling

# Example Tests

## Linear Expression Test

```cpp
TEST_F(SymbolicRegressionGPUTest, EvaluateLinearSolution) {
    // Represents: x + 2
    int nodes[] = {2, 0, 1}; // Add, Var, Const
    float values[] = {0.0f, 0.0f, 2.0f};
    
    // Test with x=1 (expect 3) and x=2 (expect 4)
    float targets[] = {1.0f, 2.0f};
    float expected[] = {4.0f, 9.0f};
    
    // ... setup and kernel execution
    
    // Verify MSE calculation
    EXPECT_NEAR(d_fitnesses[0], 13.0f, 0.01f);
}
```

## Constant Expression Test

```cpp
TEST_F(SymbolicRegressionGPUTest, EvaluateConstSolution) {
    // Represents: 5
    int nodes[] = {1}; // Const
    float values[] = {5.0f};
    
    // ... setup
    
    // Verify behavior with constant output
    EXPECT_NEAR(d_fitnesses[0], 8.5f, 0.01f);
}
```

# Running Tests

## Command Line

```cpp
# Build tests
mkdir build && cd build
cmake .. -DBUILD_TESTS=ON
make

## Run all tests
ctest

## Run specific test
./GEEPTests --gtest_filter=SymbolicRegressionGPUTest.EvaluateLinearSolution
```

### CMake Configuration

Key test configuration in `CMakeLists.txt`:

```cmake
# Enable testing
enable_testing()

# Test executable
add_executable(GEEPTests 
    src/tests/main_test.cpp
    src/tests/SymbolicRegressionGPUTest.cu
    # ... other sources
)

# Link GoogleTest
target_link_libraries(GEEPTests
    PRIVATE
    GTest::gtest
    GTest::gtest_main
    pthread
)

# Discover tests
gtest_discover_tests(GEEPTests)
```

# Best Practices

1. **Test Organization:**
    - Group related tests in the same file
    - Name tests clearly (e.g., `Evaluate[Component][Scenario]`)
2. **CUDA Specifics:**
    - Always check CUDA errors
    - Use `cudaDeviceSynchronize()` after kernels
    - Clean up allocations in `TearDown()`
3. **Assertions:**
    - Prefer `EXPECT_*` over `ASSERT_*` for multiple checks
    - Use appropriate tolerances for floating-point comparisons
4. **Test Data:**
    - Keep test cases small and focused
    - Include edge cases (empty inputs, max values, etc.)

# Adding New Tests
1. Create new test file (`.cpp` or `.cu`)
2. Add to `CMakeLists.txt`
3. Follow existing patterns for:
    - Test fixture setup
    - Kernel launching
    - Result verification

Example template:

```cpp
#include "gtest/gtest.h"
#include "YourTestFixture.h"

TEST_F(YourTestFixture, NewTestName) {
    // Arrange - setup test data
    // Act - execute functionality
    // Assert - verify results
}
```

For more complex scenarios, see the existing SymbolicRegressionGPUTest examples.
