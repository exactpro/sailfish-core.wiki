## 9 Test failures investigation

The Sailfish Regression Test library usually has the following hierarchy:

· Test Library consisting of

·· Test Scripts consisting of

···Test Cases consisting of

····Test Actions.

If any Test Action fails, its Test Case and Test Script fail too.

On the Test Script page, the report on the Sailfish ‘Test scripts’ tab is highlighted with:

-   Red if the script failed due to INIT FAILED / RUN FAILED;
-   Yellow if the script was EXECUTED but has some failed cases;
-   Green if the script was EXECUTED, and all the test cases passed or conditionally passed.

![](https://lh3.googleusercontent.com/fenVaUm2ZOyRAGaFjFD1WQtXY85hZmhbs8o5oRct3_qZ3p3NER5-NGMcTfrH3HNAX0gpflJOndAW)

The report can be downloaded as a .zip archive or opened on a new web page via the Report Link.

On the report page, there is a list of all test cases that are a part of the script, with their descriptions. They are highlighted with:

- Red for failed test cases;
- Blue for passed test cases;
- Yellow for conditionally passed test cases.

![](https://lh3.googleusercontent.com/QZUkayw57uQJk8mwr6u-no0OLnxNRpiXfPnAGYKItXcsvARZVas80svaGTuVdDShMs-aXNVAMEdS)

Left click on a row with a Test Case name. A detailed report will open with information as follows:

-   Start Time;
-   Finish Time;
-   Unique Case ID (if filled in matrix);
-   Hash of Unique Case ID;
-   View menu which provides an ability to choose if all cases/fields should be displayed or only the fields;
-   The list of Actions in the Test Case with their descriptions.

Left click on a row with a Test Action name. A detailed report will open with information as follows:

1.  A table with Action details (list of Action Parameters);
2.  Action Status with the failure reason;
3.  A table with Similar messages (for Receive or Retrieve action);
4.  Tables with parameters of Similar messages with Expected and Actual values for each parameter (Highlighted with red if there is a discrepancy).

![](https://lh3.googleusercontent.com/iuClVyswGf8YHOi8gea4-TbRw2hqtCkPY8rmnMl0ZLykeo9RrRCtPqkSV60uA6BX0iE6pn3nwEfm)

For the failed receive action the Comparison table with Expected and Actual values will be displayed as below.
![](https://lh3.googleusercontent.com/JKhAdGatymP6cVlqXN0RlgPJy9T4TNYXQBpGRbLH9h7xZm5u-kkrBnS0a7h403_HsFjPzwmIIKji)










