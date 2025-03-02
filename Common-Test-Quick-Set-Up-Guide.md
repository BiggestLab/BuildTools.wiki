# Common Test Quick Set Up Guide

 This guide is meant to be used to quickly familiarise one's self with common tests. It provides step-by-step instructions for setting up and executing common tests for system testing in Erlang applications built with rebar3. It will also demonstrate how to launch applications across two separate nodes to simulate a distributed system. If you are looking for a more detailed user guide, please visit [Erlang Common Test Introduction](https://www.erlang.org/doc/apps/common_test/introduction.html).

Note that this guide will use the default rabar3 built in common test runner.


- [[#Prerequisites]]
- [[#Setting up a simple test Suite]]
- [[#Define a test case group]]
- [[#Set up functions]]
- [[#Creating nodes for testcases]]
- [[#Resources]]

## Prerequisites
- Erlang 25 and above
- An application using rebar3 as the build tool

## Setting up a simple test Suite

To run a common test, a test suite is required, implemented as an Erlang module. The module's name should end with the suffix `_SUITE.erl`. In the test directory (which should already exist if the application is using rebar3 for unit tests), add a module, preferably named after the application or module being tested, to ensure code coverage works properly. For example, a test suite for the "test.erl" module should be named "test_SUITE.erl." Once the module is created, include the common test file:

```erlang
-module(test_SUITE).
-include_lib("common_test/include/ct.hrl").
```

This will provide some useful macros and functions from the [ct](https://www.erlang.org/doc/apps/common_test/ct) module such as:
- Functions for printing and logging
- Functions for reading configuration data
- Function for terminating a test case with error reason
- Function for adding comments to the HTML overview page

Next, we want to include and export the required `all/0` function.

```erlang
-module(test_SUITE).
-include_lib("common_test/include/ct.hrl").

-export([all/0]).

all() ->
	[].
```

The `all/0` function is expected to return a list of test cases you'd want the common test to run. To include a test case, you must first define the corresponding function, export it, and then include it in the return list of `all/0`.

```erlang
-module(test_SUITE).
-include_lib("common_test/include/ct.hrl").

-export([all/0]).

-export([test_case_a/1, test_case_b/1]).

all() ->
	[test_case_a, test_case_b].
	
test_case_a(_Config) ->
	any_return_is_a_o_k.

test_case_b(_Config) ->
	Result = a,
	1 = Result.
```

Now if you run the command `rebar3 ct` in the shell, rebar3 will look for `_SUITE` files under the test directory and run them through common test.

This should result in one passing test and one failing test. By default, rebar3 generates log files under `_build/test/log`, which include an `index.html` file. When opened, this file will display a list of test runs. Feel free to explore and experiment with the log files.

For each test case, a dedicated process is spawned to execute the test case function. A test's success or failure depends on whether the test process terminates normally or encounters an error that causes it to exit with a reason other than normal. As shown in the previous code snippet, the `test_case_b/1` function will cause its dedicated process to fail and exit with a reason, resulting in a failed test case. This means, for it to be considered a proper test case, you'd want to make sure The return value of a successful test case is irrelevant, although there are specific return values that can trigger certain actions. These will be covered later.

![[Pasted image 20250224173611.png]]
https://www.erlang.org/doc/apps/common_test/getting_started_chapter.html#introduction-for-newcomers

## Define a test case group 
This section is sourced from: https://www.erlang.org/doc/apps/common_test/write_test_chapter.html#test-case-groups The explanation is pretty strait forward

A test case group is a set of test cases sharing configuration functions and execution properties. Test case groups are defined by function [`groups/0`](https://www.erlang.org/doc/apps/common_test/ct_suite#c:groups/0) that should return a term having the following syntax:

```erlang 
groups() -> GroupDefs

Types:

GroupDefs = [GroupDef]
GroupDef = {GroupName,Properties,GroupsAndTestCases}
GroupName = atom()
GroupsAndTestCases = [GroupDef | {group,GroupName} | TestCase |
                     {testcase,TestCase,TCRepeatProps}]
TestCase = atom()
TCRepeatProps = [{repeat,N} | {repeat_until_ok,N} | {repeat_until_fail,N}]

```

`GroupName` is the name of the group and must be unique within the test suite module. Groups can be nested, by including a group definition within the `GroupsAndTestCases` list of another group. `Properties` is the list of execution properties for the group. The possible values are as follows:

```erlang
Properties = [parallel | sequence | Shuffle | {GroupRepeatType,N}] Shuffle = shuffle | {shuffle,Seed} Seed = {integer(),integer(),integer()} GroupRepeatType = repeat | repeat_until_all_ok | repeat_until_all_fail | repeat_until_any_ok | repeat_until_any_fail N = integer() | forever
```

Explanations:

- **`parallel`** - `Common Test` executes all test cases in the group in parallel.
    
- **`sequence`** - The cases are executed in a sequence as described in section [Sequences](https://www.erlang.org/doc/apps/common_test/dependencies_chapter#sequences) in section Dependencies Between Test Cases and Suites.
    
- **`shuffle`** - The cases in the group are executed in random order.
    
- **`repeat, repeat_until_*`** - Orders `Common Test` to repeat execution of all the cases in the group a given number of times, or until any, or all, cases fail or succeed.


## Set up functions

A test suite can include optional setup functions. For each `init_per_*` function defined, there must be a corresponding `end_per_*` function, which must return the passed config parameter. You can define the following three types of setup functions:

- `init_per_suite/1`: This function is called before the first test case is called. This is done once. `end_per_suite/1` is called after the last test case is executed. It is meant to be used to clean up after `init_per_sute/1`
- `init_per_group/2`: This function is used to define the set up function that will be executed before a grouped test case begins. After execution of the group is finished, function `end_per_group/2` is called. To specify which group the function should set up for, pattern match the first argument with the corresponding group atom name. Wild card can be used to set up for all groups.
  For example:
```erlang
init_per_group(group_test_case_1, Config) ->
	%% Init only for "group_test_case_1" group.
	DatabaseRef = database:start(),
	[{database_ref, DatabaseRef} | Config].

init_per_group(_, Config) ->
	%% Init for rest of group.
	Config.

end_per_group(_, Config) ->
	%% End case for all groups.
	DatabaseRef = ?config(database_ref, Config),
	database:close(DatabaseRef).
	
```
- **`init_per_testcase/1`**: As the name suggests, this function is executed before **each** test case. Similarly, **`end_per_testcase/1`** is executed after each test case.

Each setup function receives a `config` parameter, which contains configuration details such as `data_dir` and `priv_dir`. For more information about the data directory and private directory, refer to [Erlang Common Test Documentation](https://www.erlang.org/doc/apps/common_test/write_test_chapter#data_priv_dir).

All setup functions are required to return the `config` parameter, but they may also modify or add to it as needed to prepare for the upcoming test cases.

## Creating nodes for testcases 

First, make sure that when running the Common Test via rebar3, the command includes `--sname ct` to ensure that the rebar3 Common Test is started with a node.

Now, we can use the `peer` module, which simplifies node creation for testing. To start a node, simply use the macro: `?CT_PEER()`. You can pass initial command-line arguments by providing them as a list. For example:

```erlang
?CT_PEER(["-env", "TEST", "1"])
```

This will start a node with the environment variable `TEST` set to the value `"1"`.

`?CT_PEER` returns a tuple: `{ok, PeerPID, NodeName}`

- **ok**: The atom `ok`, indicating successful execution.
- **PeerPID**: The process ID (PID) used with various functions provided by the `peer` module. For more details, refer to the [peer module documentation](https://www.erlang.org/docs/25/man/peer.html).
- **NodeName**: The atom name of the started node, which is generated based on the current function name, test suite, and other factors.

Note that using this macro will spawn the node and link it to the current process. This means that if the linked process dies, the peer node will also terminate. Since the setup function process terminates after execution, you must `unlink` the peer process to ensure that the node remains alive.

Example node test suite: 

```erlang 
-module(test_SUITE).
-include_lib("common_test/include/ct.hrl").

-export([
    all/0,
    init_per_testcase/1,
    end_per_testcase/1
]).
-export([test_case/1]).

all() -> [start_node].

init_per_testcase(Config) ->
	TestNode = start_node(),
	[{test_node, TestNode} | Config].

end_per_testcase(Config) ->
    Config.

test_case_1(Config) ->
	TestNode = ?config(test_node, Config),
	% Do something here with the node 
	ok.

start_node() ->
    {ok, TestPeer, TestNode} = ?CT_PEER(),
	% Unlink to keep node alive for test cases, after set up function.
	unlink(TestPeer)
    % Add all complied project erlang module to code path
    ok = rpc:call(TestNode, code, add_paths, [code:get_path()]),
    % Start test application on peer node
    {ok, _} = rpc:call(TestNode, application, ensure_all_started, [test_application]),
    TestNode.

```

## Resources
- https://learnyousomeerlang.com/common-test-for-uncommon-tests
- https://www.erlang.org/doc/apps/common_test/introduction.html
- https://max-au.com/2022/01/06/peer/