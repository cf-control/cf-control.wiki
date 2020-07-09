Welcome, fellow developer! You have managed to complete the first step towards writing your own system tests already: you've found this page. Read on to understand how the system tests support in our project works, how you can write your own classes and how you can interact with an actual Cloud Foundry instance in order to test the creation of services, applications etc.


## System tests -- what's that?

In the context of this project, we consider system tests to be tests which simulate an actual execution of the tool. This is done by running the `main(...)` method of the main class with suitable arguments, and check the output the tool generates against what we'd expect.

System tests utilize a set of classes specially made for this purpose. They all derive from an abstract base class. They utilize a special manager class to create temporary CF spaces for every single test case to ensure tests don't influence each other and allow for parallel executions (like, having the CI and devs run tests concurrently).

Please note that the runtime cost of system tests which work with the CF instance is rather high. A simple test which creates a temporary space for testing and checks that it is actually has a runtime of around 20-30 seconds. More complex tests can exceed a minute each.


## How to run system tests

There are simple system tests which don't require a connection to a suitable Cloud Foundry instance. However, the majority requires you to provide credentials and connection data.

All system tests which derive from `SystemTestBase` use lazy initialization to configure the Cloud Foundry connection. This means that only for tests which want to access the CF instance, credentials are required. The credentials are passed as environment variables. A user needs to set the following variables before running the tests:

- `CF_USERNAME`
- `CF_PASSWORD`
- `CF_API_ENDPOINT`
- `CF_ORGANIZATION`

The environment variables correspond to their CLI option counterparts.

*Note: as mentioned before, the system tests expect to have access to an organization inside which they can create new spaces for every test. Please make sure the user you use has sufficient permissions in the organization. It is recommended to create a separate organization and a special machine user to run system tests on a CI service.*

The system tests introduce special new Gradle tasks: `systemTests` and `nonSystemTests`. You can probably guess from the names what their purpose is. `test` is still available, and will run both sets of tests.


## System tests "framework"

The tests package contains a "microframework" (note the quotes) which help you write system tests. This section outlines the most important classes, and how they're supposed to be used.


### `SystemTestBase`

`SystemTestBase` is the abstract base class used by all system tests. It provides not only a convenient way to simulate a regular execution of cf-control (capturing all console output), it further provides a convenient way to create temporary spaces on a suitable Cloud Foundry instance (per test case).

But enough talking, let's dive into the world of system testing, shall we? Here's a minimal example test case:

```java
package cloud.foundry.cli.system;

import cloud.foundry.cli.system.util.ArgumentsBuilder;
import cloud.foundry.cli.system.util.RunResult;
import org.junit.jupiter.api.Test;

public class MySystemTestCase extends SystemTestBase {
    @Test
    public void testUsage() {
        // could optionally add more arguments
        String[] arguments = new ArgumentsBuilder()
                .build();

        // run the base controller's main()
        // run results provide information on the exit code, and provide the
        // captured contents of the stdout and stderr streams
        RunResult runResult = runBaseControllerWithArgs(arguments);
        assert runResult.getExitCode() != 0;
        assert runResult.getStreamContents().getStdoutContent().length() == 0;
        assert runResult.getStreamContents().getStderrContent().length() > 0;
    }
}
```

Doesn't seem too hard to use, does it? Let's have a closer look at the new classes respectively methods used in this example.

First of all, an `ArgumentsBuilder` is used to compose a `String` array. It is pretty similar to a regular `StringBuilder`, but its methods are designed to make adding typical CLI parameters easier (for instance, options like `-o myvalue`). In our example, we don't use any of these flags yet.

Once the arguments are built, we use `runBaseControllerWithArgs(...)` to simulate an actual execution of *cf-control*. This and its alternative versions are inherited from `SystemTestBase`. They all have in common that they return a `RunResult`. Those objects store the exit code which the program would've normally exited with. The `runBaseController*` methods also capture all the output the program would write to the `stdout`/`stderr` streams. You basically receive all the feedback a normal user would see in a way so you can check them against values you'd expect to verify that the execution was correct.

That's it for a simple test, basically. Examples of such simple tests are the `LogFileTest` as well as the `StandardErrCapturingTest`.

Now, you might ask, "But how can I access CF? You haven't showed me yet!", and you'd be absolutely right. We explain this in detail in the following section.


## `SpaceManager`

It has shown that we need to have temporary spaces for system tests for multiple reasons. Only this way, we can ensure a set of preconditions (no other services/applications/... in the space at the beginning of the test), allow tests to perform whatever operations they need to, and clean up everything afterwards again properly.

The class which magically hides away all this behind a simple interface is the `SpaceManager`. The manager takes care of creating the space and removing it after you're done, and provides a set of simple to use methods to create applications, services and other entities for testing purposes.

The user typically shouldn't instantiate this class themselves. The `SystemTestBase` provides a function called `createSpaceWithRandomName` which, well, creates a space following a common naming scheme, with a suitable-size random component which should reduce the chance for collisions to a more than appropriate level.

`SpaceManager` implements the `AutoCloseable` interface, and it's highly recommended to use it following the so-called ["try-with-resources idiom"](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html). This is illustrated in the following real-life example:

```java
    @Test
    public void testEmptySpace() {
        try (SpaceManager spaceManager = createSpaceWithRandomName()) {
            ArgumentsBuilder args = new ArgumentsBuilder()
                    .addArgument("get");

            RunResult runResult = runBaseControllerWithCredentialsFromEnvironment(args, spaceManager);

            String outContent = runResult.getStreamContents().getStdoutContent();
            assert outContent.length() > 0;

            // parse YAML from stdout and check it for validity
            ConfigBean rootBean = loadConfigBeanFromStdoutAndAssertItsValidity(outContent, spaceManager);

            SpecBean spec = rootBean.getSpec();
            assert spec.getApps() == null;
            assert spec.getServices() == null;
            assert spec.getSpaceDevelopers().size() > 0;

            // TODO: check log contents
            String errContent = runResult.getStreamContents().getStderrContent();
            assert errContent.length() > 0;

            assert runResult.getExitCode() == 0;
        }
    }
```

This example has been copied from the source code of the `GetAllCommandTest`. There's a few noticeable differences to our previous, simpler example. First of all, we actually add a positional argument this time. Also, we use a different method called `runBaseControllerWithCredentialsFromEnvironment` to simulate our execution. This method is also inherited from `SystemTestBase`, and takes an `ArgumentBuilder` directly instead of a `String` array. The reason is that it appends the typical options needed to log into the CF instance and perform operations.

The `get` command used in this example prints YAML to `stdout`. Therefore, the test reads that in again and validates that the YAML matches what we'd expect. Finally, it checks that *something* was logged (it doesn't evaluate the contents in depth here), and that the execution was apparently successful (we trust the program to exit with an error code otherwise).

It is noteworthy that we use "try-with-resources" rather than setup/teardown functions to manage the space. It has shown that tests frameworks in Java aren't necessarily good at running teardown properly when exceptions occur. Using this idiom pretty much ensures that the cleanup is attempted, and it's an acceptable amount of duplicate code in every test case (classic try-finally would be more elaborate). Might be optimized in the future.

To create services or applications for testing purposes, `SpaceManager` provides two methods: `requestCreationOfApplication(ApplicationBean)`               and `requestCreationOfService(ServiceBean)`. You might wonder about the strange names: yes, those methods don't actually create anything directly, but schedule requests to create entities in the test space. The idea is that you can schedule the creation of all your objects and then have them be created concurrently by the space manager, ideally reducing the overall runtime cost. You need to run `createRequestedEntities()` in order to perform the creation operations.

One noteworthy feature of the space manager is that it can clean up its space completely. As an author of a test, you do not need to worry about removing anything you'd created on CF. When used with the "try-with-resources" approach, the space and everything it contains are cleaned up automatically, no matter whether your test succeeds or not.

Now that we learned how to write basic system tests and perform operations on CF, let's have a closer look at the objects used to call and returned by the `run*` methods. The following section provides an overview about those classes.


### `ArgumentsBuilder`, `RunResult` and `StreamContents`

As shown before, `ArgumentsBuilder` is a builder-pattern-style class which conveniently generates an `String[] args` compatible array. It provides the methods `addArgument` to append positional arguments and `addOption` to append key-value options. It would be fairly easy to extend it with additional methods (e.g., `prepend*`).

`RunResult` is a simple data class providing both the exit code of a run simulation, and the captured contents of `stdout` and `stderr` in a `StreamContents` member. You can query all the data easily.

As long as you use all these classes as intended (i.e., through the interfaces in the `SystemTestBase` presented before), writing system tests should be really easy.


### Further classes in the "framework"

The capturing of the output streams is handled by the so-called `StreamManager`. One has to install new streams in place of the old ones, and has to restore the old ones once the simulation is finished. It contains quite a few workarounds for Java annoyances which usually prevent logs from being captured correctly, so you don't have to worry about that.

To capture the exit codes rather than having the termination be aborted by `System.exit` calls in the controllers, a special security manager with the very creative name `PreventExitSecurityManager` is installed by the methods in `SystemTestBase`. It throws the similarly creatively named `SystemExitException` on such calls which are caught in the `run*` methods.
