
## 5  Sailfish Test Scripts basics

This chapter provides a brief overview of Sailfish test scripts and basic instructions about their support and update.

### 5.1 Test Actions

In simple terms, a Sailfish test script is a sequence of actions aimed either at sending a message to the system under test or at listening to the system’s response. Typically, these actions go in pairs: an inbound test message is sent to the system and the corresponding outbound message is expected from the system. In addition to these input-output action pairs, there are auxiliary service actions aimed at introducing pauses, sleep periods and counts. We provide a brief overview of the available actions further in this chapter.

Example:

| #Description | #action| #message_type | Side | OrderQty | Price |
| ------------ | ------ | ------------- | ---- | -------- | ----- |
||test case start||||
|Sending a 'NewOrderSingle' client-initiated message to server according to the dictionary set up in the service or according to the value of #dictionary field.|send|NewOrderSingle|BUY|1000|%{Price}|
|Receiving an 'ExecutionReport' server-initiated message to client with status 'New'.|receive|ExecutionReport|${buyside_order.Side}|${buyside_order.OrderQty}|${buyside_order.Price}|
|Sending a 'NewOrderSingle' client-initiated message to server according to the dictionary set up in the service or according to the value of #dictionary field.|send|NewOrderSingle|SELL|1000|%{Price}|
|Receiving an 'ExecutionReport' server-initiated message by server to client with status 'New'.|receive|ExecutionReport|${sellside_order.Side}|${sellside_order.OrderQty}|${sellside_order.Price}|
|Receiving an 'ExecutionReport' server-initiated message to client with status 'Filled'.|receive|ExecutionReport|${buyside_order.Side}|${buyside_order.OrderQty}|${buyside_order.Price}|
|Receiving an 'ExecutionReport' server-initiated message to client with status 'Filled'.|receive|ExecutionReport|${sellside_order.Side}|${sellside_order.OrderQty}|${sellside_order.Price}|
| |test case end| | | | |


### 5.1.1 ‘Send’ action

The ‘Send’ action is used to send an **inbound** test message into the system under test.

 - The message will be constructed according to the rules of the selected interface dictionary;
 - The message will be routed to the server via an interface channel and on behalf of the user according to the selected Sailfish service;
 - The message will contain all fields and values that were selected for this operation.

### 5.1.2 ‘Receive’ action

The ‘Receive’ action is used to define the parameters of an **outbound** system message so that it could be filtered and found among the others. This is a verification message which can have a Passed or a Failed result. To Pass this action, the outbound system message should comply with all three conditions listed below:

1. The message should contain exactly the same pairs of fields/values that were defined for this verification (However, the incoming messages may contain more optional fields than was defined in the matrix);

2. The message should be received within a defined timeout;

3. The message should be received via the service and by the user that were defined for this verification.

If any one of the above conditions was not met, the ‘Receive’ action will fail.

Actually, the ‘Receive’ action defines the parameters of an outbound system message, which is expected as a response to an inbound (‘Send’ action) message.

Note: Sailfish does not validate outbound system messages tag by tag – Instead, Sailfish is searching for the message that has exactly same pairs of parameters/values that were defined in ‘Receive’ action.

### 5.1.3 ‘Retrieve’ action

The ‘Retrieve’ action works the same way as the ‘Receive’ action does, except for one difference:

 - For the ‘Receive’ action, Sailfish will be searching for a message with predefined parameters in the Sailfish’s memory and the search range will be limited by the action timeout;
 - For the ‘Retrieve’ action, Sailfish will be searching for a message with predefined parameters in the Sailfish’s storage, and the search range is not restricted.

### 5.1.4 ‘Count’ action

The ‘Count’ action works like the ‘Receive’ action, with an extra condition: to Pass the action, the number of received messages should be equal to the parameter that was defined for this verification.

### 5.1.5 Other actions

There is a number of auxiliary and service actions that can be used to improve test script usability and performance. The most popular actions are:

 - **GetCheckPoint** - to set the time marker in memory of Sailfish where all outbound system messages for all enabled services are stored during test case execution; the marker can be further used by the ‘Receive’ action to start the limit of the range in Sailfish cache in which the expected message should be searched;
 - **Sleep** - to set delays – where and if needed - in milliseconds before other actions;
 - **AskForContinue** - is used to pause the test case. It calls a GUI window offering the user to "stop" or "continue" test execution;
 - **SetVariables** - is used to define variables. It should be used with the following columns:

· #reference — variable name;

· with any other columns (tags) that contain values of the declared variable;
 - **SetStatic** - to pass the parameters between test cases. It uses the following columns:

· #reference — static variable name;

· #static_type — variable type;

· #static_value — static variable value.

A static variable can be set by a constant (e.g. 100 or VALUE) or by reference to a previously defined ${order.field_name} field. A static variable cannot be set by reference to the #{function_name} function. A static variable can be referenced from an action using the following syntax: %{static_variable_name}

For a complete list of available actions, refer to Sailfish HELP.

