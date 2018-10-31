# Intro
**Note**: Firmware unit testing is still heavily a WIP. There are many things that are likely to change such as the build system and mocking strategy. So please keep this in mind and be prepared for large changes.

Firmware unit testing is facilitated through the [Unity](https://github.com/ThrowTheSwitch/Unity) unit testing framework. This allows us to build individual parts of the codebase and test their functions in an isolated environment. Currently, these builds are orchestrated by a single makefile.

Unity needs to be cloned separately from OpenCellular - it's not included in the OC repo. By default, we assume it sits at the same level as the `OpenCellular` repo. This can be configured in `test/makefile` if Unity is cloned to another location.

# Anatomy of a unit test
File | Description
--- | ---
src/* | The FW module files you wish to test
fake/* | Optional - any fake files this module depends on
test/suites/Test_*.c | The test suite you'll be executing on this module (collection of test cases that call the functions you're exercising)
unity.c | Unit testing framework
test/makefile | Ties together the files that will be built for each test suite
test/build/Test_*.out | A test suite executable - this can be invoked manually for debugging if required
test/results/Test_*.testresults | The output from a given test suite that is aggregated and analyzed by a ruby script after executing all tests

A basic unit test operates as follows:
- module.c is compiled into Test_module.exe along with test suite and supporting C files
- Unity runs Test_module.exe
- Output is analyzed and Unity generates a report summarizing passes/failures

# Adding new unit tests
1. Create a new `Test_*.c` file in test/suites
2. Modify `test/makefile` to include the new test (see below)
    - This is the most volatile part of the system right now - it's pretty cludgy to add a new test right now, but it works

## Modifying the Makefile
New suites are added below the line
```makefile
# Test-specific build rules (add entries here for each new test suite)
# =============================================================================
```
The format for a test suite is as follows:
```makefile
$(PATHB)Test_[suite]$(TARGET_EXTENSION): $(STD_FILES) [FW files go here]
	$(C_COMPILER) $(CFLAGS) $(INC_DIRS) $(SYMBOLS) $^ -o $@
```

For example, the PCA9557 test suite requires 3 FW files - the PCA driver, `i2cbus.c` and the fake I2C driver to isolate the driver and capture the register transactions (this list is held in the TEST_LTC4015_SRC variable for readability):
```makefile
TEST_LTC4015_SRC=$(OCWARE_ROOT)/src/Devices/ltc4015.c $(OCWARE_ROOT)/src/Devices/i2cbus.c fake/fake_I2C.c
$(PATHB)Test_ltc4015$(TARGET_EXTENSION): $(STD_FILES) $(TEST_LTC4015_SRC)
	$(C_COMPILER) $(CFLAGS) $(INC_DIRS) $(SYMBOLS) $^ -o $@
```

# Running Tests
The makefile in the FW root now contains a `test` target, so you can run unit tests simply by calling `make test` from the FW root. Alternatively, `test/makefile` may be invoked directly from the `test` directory. This gives slightly finer control over testing as you can `make clean test` without blowing away actual firmware builds in the root.

For detailed test results, each test creates a `test/build/results/Test_*.testresults` file that may be analyzed in the event of test failures (this is where `printf` statements end up routed to).

## Running Specific Tests
If only specific tests need to be run, the makefile supports the autotools style of providing a list of tests to run:
```bash
make test TESTS='Test_pca9557 Test_ltc4015'
```

## Example Output
This is the output from running the unit tests through Cygwin
```bash
$ make clean test
rm -rf build/
mkdir -p build/runners/
mkdir -p build/results/
ruby ../../../../../Unity/auto/generate_test_runner.rb --suite_setup="extern void suite_setUp(void); suite_setUp();" --suite_teardown="extern void suite_tearDown(void); suite_tearDown(); return num_failures;" suites/Test_pca9557.c build/runners/Test_pca9557_Runner.c
gcc -std=c99 -Wall -Wextra -Wpointer-arith -Wcast-align -Wwrite-strings -Wswitch-default -Wunreachable-code -Winit-self -Wmissing-field-initializers -Wno-unknown-pragmas -Wstrict-prototypes -Wundef -Wold-style-definition -DTEST -I. -Isrc -I../../../../../Unity/src -I.. -I../src -Ixdc_stubs -IC:/ti/tirtos_tivac_2_16_01_14/products/bios_6_45_02_31/packages/ -IC:/ti/tirtos_tivac_2_16_01_14/products/tidrivers_tivac_2_16_01_13/packages/ -IC:/ti/xdctools_3_32_00_06_core/packages/  ../../../../../Unity/src/unity.c suites//Test_pca9557.c build/runners/Test_pca9557_Runner.c ../src/Devices/pca9557.c ../src/Devices/i2cbus.c fake/fake_I2C.c -o build/Test_pca9557.exe
./build/Test_pca9557.exe > build/results/Test_pca9557.testresults 2>&1
ruby ../../../../../Unity/auto/generate_test_runner.rb --suite_setup="extern void suite_setUp(void); suite_setUp();" --suite_teardown="extern void suite_tearDown(void); suite_tearDown(); return num_failures;" suites/Test_ltc4015.c build/runners/Test_ltc4015_Runner.c
gcc -std=c99 -Wall -Wextra -Wpointer-arith -Wcast-align -Wwrite-strings -Wswitch-default -Wunreachable-code -Winit-self -Wmissing-field-initializers -Wno-unknown-pragmas -Wstrict-prototypes -Wundef -Wold-style-definition -DTEST -I. -Isrc -I../../../../../Unity/src -I.. -I../src -Ixdc_stubs -IC:/ti/tirtos_tivac_2_16_01_14/products/bios_6_45_02_31/packages/ -IC:/ti/tirtos_tivac_2_16_01_14/products/tidrivers_tivac_2_16_01_13/packages/ -IC:/ti/xdctools_3_32_00_06_core/packages/  ../../../../../Unity/src/unity.c suites//Test_ltc4015.c build/runners/Test_ltc4015_Runner.c ../src/Devices/ltc4015.c ../src/Devices/i2cbus.c fake/fake_I2C.c -o build/Test_ltc4015.exe
./build/Test_ltc4015.exe > build/results/Test_ltc4015.testresults 2>&1
ruby ../../../../../Unity/auto/unity_test_summary.rb build/results/

--------------------------
OVERALL UNITY TEST SUMMARY
--------------------------
10 TOTAL TESTS 0 TOTAL FAILURES 0 IGNORED
```

# Debugging Tests
Since each test suite is simply a native executable, they can be invoked manually with gdb if needed:
```bash
gdb test/build/Test_pca9557.out
```

# Faking i<sup>2</sup>c Devices
As the majority of our system consists of i2c drivers, we need a robust method for testing these devices. Fortunately, most of the devices we use are also very simple and can be represented as a collection of registers. My first pass for a generic module to mock these devices is `fakes/fake_I2C.c`. This file mocks the TI-RTOS `I2C.c` (`I2C_open`, `I2C_transfer`, etc.).

The current driver only supports 'simple' mode which directly accesses the register table, however down the road we could easily add a more advanced mode that allows hooks to be provided for read/write operations for more complex devices (eg. some devices don't allow writing to registers at certain times).

## Basic Use
- Allocate a table to represent the device's registers (each index represents a register address)
- Initialize the fake i2c driver `fake_I2C_init`
- Register a new I2C device on a given bus/address `fake_I2C_registerDevSimple`
- Read/write to the allocated register table as required to mock the device

## Example
Here we'll show an example with the PCA9557 IO expander as it's a simple device
1. Allocate a register table for the mocked device with enough addresses for each register (note, the size of each entry should correspond to the size of registers on the device, if we were to use a device with 16-bit registers instead, we'd allocate a `uint16_t` array instead):
    ```C
    static uint8_t PCA9557_regs[] = {
        [0x00] = 0x00, /* Input values */
        [0x01] = 0x00, /* Output values */
        [0x02] = 0x00, /* Polarity */
        [0x03] = 0x00, /* Dir Config */
    };
    ```
2. Initialize the driver & register the fake device table
    ```C
    void suite_setUp(void)
    {
        fake_I2C_init();

        fake_I2C_registerDevSimple(I2C_BUS, I2C_ADDR, PCA9557_regs,
                                   sizeof(PCA9557_regs), sizeof(PCA9557_regs[0]),
                                   sizeof(uint8_t));
    }
    ```
3. Use the mocked driver
    ```C
    TEST_ASSERT_EQUAL(RETURN_OK,
                      ioexp_set_output(OC_SS_RF, I2C_ADDR, 0x11));
    TEST_ASSERT_EQUAL_HEX8(0x11, PCA9557_regs[0x01]);

    PCA9557_regs[0x01] = 0x0C;
    TEST_ASSERT_EQUAL(RETURN_OK,
                      ioexp_get_output(OC_SS_RF, I2C_ADDR, &output_val));
    TEST_ASSERT_EQUAL_HEX8(0x0C, output_val);
    ```