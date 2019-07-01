


# Sailfish  User Manual - Exactpro

## 1 Introduction
Sailfish is a test automation tool for testing bi-directional message flows in distributed trading platforms and market data delivery systems. The tool interacts with system under test via client-facing and internal protocols, including REST API. The purpose of Sailfish is to minimize manual intervention required to execute test suites. In its more sophisticated deployments, Sailfish makes it possible to achieve fully autonomous ordered test execution that does not require ongoing operator monitoring.

Sailfish has a modular structure, whereby a shared framework is used in conjunction with specialized plug-ins. Separate plug-ins are used for each project and include necessary protocol services, such as industry-standard protocols (e.g. FIX) and proprietary protocols.

## 2 Prerequisites for Installation

Sailfish is a cross-platform application. This section provides information regarding the recommended configuration of the system to install Sailfish.

### 2.1 Operating System

The prerequisites for installation are as follows:

1. Windows 32 bit (XP or higher) / Suse Linux (Enterprise Server 11 or higher);

2. User account with admin privileges.

### 2.2 Software Requirements

1. JDK 1.8u201 or higher

2. Tomcat 9.0.17 or higher (you can download tar.gz distributive from [tomcat.apache.org](https://tomcat.apache.org/download-90.cgi))

3. Supported DBMS

 - MySQL server 5.5 or higher (exclude 7 or higher);
 - Postgresql 9.1 or higher;
 - Any DBMS with supporting JDBC driver and Hibernate Dialect.

### 2.3 Hardware Requirements

The hardware requirements for successful installation are as follows:

1. Dual core processor 2.5 GHz (Intel, AMD);

2. 4GB RAM (recommended);

3. 10 GB HDD.

### 2.4 Browser Requirements

Google Chrome 65.0.3325.181 or higher.

## 3 Installation

Before starting the installation of Sailfish on a computer, make sure that it meets the requirements outlined in section 2. Make sure that MySQL/PostgreSQL and Tomcat servers have been deployed.

### 3.1 Installation

#### 3.1.1 Linux

1. Create 2 folders on any disc with a sufficient amount of space: Sailfish/  - it will contain the application itself, and tmp/ – a temporary folder for archives.

2. Download the Tomcat server (apache-tomcat-8.x.xx or higher, e.g.: [http://mirror.linux-ia64.org/apache/tomcat/tomcat-9/v9.0.12/bin/](http://mirror.linux-ia64.org/apache/tomcat/tomcat-9/v9.0.12/bin/) pache-tomcat-9.0.12.tar.gz).

3. Unpack it to the Sailfish folder created in step 1 above.

**NOTE!:** Please note that Apache Tomcat is not a part of the Sailfish installation archive and should be installed separately ([https://tomcat.apache.org/download-90.cgi](https://tomcat.apache.org/download-90.cgi)).

4. Download a set of Sailfish installation files – the core distributive for Sailfish and the required plug-ins. (Alternatively, you can request them from GitHub [https://github.com/Exactpro/sailfish-core](https://github.com/Exactpro/sailfish-core)).

Usually, the archive with the core set of files contains the following: DB, Tomcat, Workspace folders and a file named sfgui.war.

![](https://lh3.googleusercontent.com/q27KzwFXY4-gSx2kGBsi1p2FbMJyuyuEFaHH_8Q_hhxjsSF9pQvHrtsDE3BagPyDZvEPSRVeEJyQ)

5. Unzip the archive with the core set of files to the tmp/ folder created in  step 1 above.

6. Create folder in <<Deployed Tomcat>Deployed Tomcat>/webapps/demogui.

7. Extract the war archive from <<tmp>tmp>/sfgui.war file to the <<Deployed Tomcat>Deployed Tomcat>/webapps/demogui folder.

8. Extract the zipped archive with Sailfish plugins to the <<Deployed Tomcat>Deployed Tomcat>/webapps/demogui folder.

9. The <<tmp>tmp>/DB folder contains different scripts for creating databases. There are ready-made sets of scripts for MySQL and PostgreSQL.

10.  For example, you can choose the create_mysql_db.sh file to define the correct parameters of the database. It may also be required to set up a “superuser” password. You can pass the required options as script arguments (create_mysql_db.sh -superpaassword <<super user name>super user name>).

11.  Save the changes to the create_mysql_db.sh file and launch it to create the DB for Sailfish.

**NOTE!:** This procedure should be performed after each version update of Sailfish before launching the new version of it.

12.  Launch the startup.sh file.

13. Sailfish GUI will be available via the following link in your browser: [http://localhost:8080/demogui](http://localhost:8080/demogui/).

#### 3.1.2 Windows

If you have the Windows operating system - you will need to run .bat batches instead of .sh ones. All other operations should be the same as in section 3.1.1.

### 3.2 Sailfish update

1. Shut down Sailfish by launching shutdown.bat/sh.

2. Create a back-up folder in Sailfish/.

3. Back up the files from <<Deployed Tomcat>Deployed Tomcat>/webapps/demogui folder to the back-up folder (this allows using the current build if a new build has issues).

4. Download the sfgui.war archive installation file (Alternatively, you can request it from GitHub [https://github.com/Exactpro/sailfish-core](https://github.com/Exactpro/sailfish-core)).

5. Extract the sfgui.war archive file to the <Deployed Tomcat<Deployed Tomcat>>/webapps/demogui folder replacing the earlier files.

6. Start Sailfish by launching startup.bat/sh.

7. Sailfish GUI will be available via the following link in your browser: [http://localhost:8080/demogui/](http://localhost:8080/sfgui/).

### 3.3 Several Sailfish WEB UIs under one Tomcat

#### 3.3.1 Linux

It’s required to configure a separate demogui folder in the Sailfish/apache-tomcat-8.5.33/webapps folder and configure separate DBs for each Sailfish.

1. To create a new DB, the create_mysql_db.sh file can be used (see section 3.1. point 8). Update the .sh file with the new DB name (e.g. sailfish2) and execute the .sh file:

![](https://lh3.googleusercontent.com/Bp53PN-BbK1dhwS0Aj5c15i1nvS9SZUGtaxEARuRfQiz3DzEyiYiv6a4XUSMa5geq7638PIuexED)

2. Navigate to the Sailfish/apache-tomcat-8.5.33/webapps folder.

3. Copy the /demogui folder and rename it, e.g. demogui2.

<img src="https://lh3.googleusercontent.com/iyi74HshtzkySbkkZLva3vKCNlPgSNvN4PHOUO9W9_XQqH0VqkGH5lgZ4Iq8g0ZDOGor3nA3LCBK" width="150" height="160" />

4. Navigate to the demoqui2/cfg  folder and update the hibernate.cfg.xml file as follows:

update the ‘hibernate.connection.url’ section with the corresponding new DB name:

<img src="https://lh3.googleusercontent.com/QtNuhKU3mYl_In2J1blcja5UGQe4e4h-LUOHzottwFchGYWHD9fELPw3uAdQxPLfcDP36SngkfYT" width="660" />

5. Navigate to the Sailfish/apache-tomcat-x.x.xx/bin/ directory and launch the startup.sh file.

6. Both Sailfish UIs (demogui and demogui2) will be available in your browser:

demogui - on  [http://localhost:8080/demogui/](http://localhost:8080/sfgui/)

demogui2 - on  [http://localhost:8080/demogui2/](http://localhost:8080/sfgui2/)

**NOTE!:**  A restart of Tomcat triggers a restart of all Sailfish applications.

#### 3.3.2 Windows

If you have the Windows operating system - you will need to run .bat batches instead of .sh ones. All other operations should be the same as in section 3.3.1.

## 4 Sailfish Web UI

### 4.1 Environment Page

The “Environment” tab in Sailfish, allows the user to manage the services and their parameters. “Services” in Sailfish  are used for configuring settings for specific connections.

If there is a need to verify the same business scenario on another system – it is not necessary to re-build your test script – you can simply change the connection to the environment and run the existing script without any modifications.
![](https://lh3.googleusercontent.com/xUeGlotJRjgvLndQXv0rwltUnZsdUPuv9pSI15BQ80T3sC-G7KxgWvCPXMDcI-hr75323XLbvvD0)

A new service can be added by pressing the “Add” button:

<img src="https://lh3.googleusercontent.com/ZVhCS-dzryfrEcjfhzUJQuIuxW3UY-LTF1rm1AAl0w-CajcEkLKSf1-dZlcFd8LH10YrArk5S3IW" width="300" height="150" />

Service parameters also need to be specified. There are Required and Optional parameters. The Required parameters will be taken by Sailfish as key values.

![](https://lh3.googleusercontent.com/wNVgrN4gtgGxt-lw1amQye2YyqTtVUo9C6Y_wJDR2EHUHyEun-KMqUHYOnWykWMsUgtuf87nojAp)

Below is the example of a Test Service Required and Optional parameters setup for a FIX client.
![](https://lh3.googleusercontent.com/pcMuGOVUtTKKRJase6LHBaWMJRrGEUvecg3pT60UbUOKR8aFJeGE_Je6N6Zws6r0wkEvQ53o-FEQ)
![](https://lh3.googleusercontent.com/zZkVaoWGGCGk2wCa_jAgN2LPQJMYzpQcubIDZc6-lixPrFPPCVaBZWklFGZAHtvQhJo2T__pAabG)
![](https://lh3.googleusercontent.com/sSJ9kBkM6U4Vc8hEsDy1LBdwUiM9yQ6ODmewze_xl7eIzN1IxwmQa3LhasXCZYKJGGb525LJw0t2)
![](https://lh3.googleusercontent.com/ZU1In2NdZx2btCIpAe5SfT5Dlr4qB4d9BI4dWkTK3s_ZMPBWHB5fL3FTdbSS012zY-ihN-rhT3sK)
![](https://lh3.googleusercontent.com/PTAbyNXzFEXbGzSXcOxiC33gVtSuAYEslDwqP7Zx2w761uIjAbWVZDVupWF90fOH2ynoGKNd4yFz)
![](https://lh3.googleusercontent.com/YFASc1iFum4UtdWdXBKWl8O4nDLOG74pkGUdiUfWlANcoygEVgWFlGraPSKTNC1vUbxzKvmlN0g1)![](https://lh3.googleusercontent.com/UO-xHqkVqVFWxT0QXU6VRBFe5xPDBYAxk0jmuUoEWP9STYZWY6AzfhalM0sCFnqbCcHm42wENh11)

Once the environment is configured, the connection can be started by pressing “Start”.
![](https://lh3.googleusercontent.com/EMvgTXe5rlzrQROp7tDEEUKipQcwk-lOS5mSAd-vDgQ4Dn2zeRaaBuRDFphuEu89G4V1F2kk5ob9)

If it is started successfully, you will see the “Started” status.

![](https://lh3.googleusercontent.com/UO-xHqkVqVFWxT0QXU6VRBFe5xPDBYAxk0jmuUoEWP9STYZWY6AzfhalM0sCFnqbCcHm42wENh11)

If the connection configuration is incorrect, the status will be ERROR.  
If a connection can't be established at the current time, the status will be WARNING.

### 4.2 Test Script Page
![](https://lh3.googleusercontent.com/gHSXeR8ZNEZMEJ53-_vN2-yrephK3zeqk82A8uP3-LO7KqZJGRqD1nNJIEFE6tn6oAY8cFECzQzM)

The Test Scripts tab allows the user to perform the following:
1.  Upload an existing matrix (a CSV/XLS/XLSX file): the user can see all uploaded matrices as a list; the name, date and time of uploading are indicated;

![](https://lh3.googleusercontent.com/yi76y7YY_gRxFVgCN4r1GquhYVYoFDm5onPdkBVQ7pyXNPhKnBsgnCA8RdXN84XynGuaZxQmYgiX)

2.  Create an empty form, so that the users’ own test cases could be written within Sailfish editors;
3.  Manage the list of uploaded or created matrices, i.e. to delete, edit, and launch a few selected matrices, a single matrix, or a group of matrices for execution. There are two options for launching the matrices for executions in the management panel at the bottom of the page:
 -  - ![](https://lh3.googleusercontent.com/6RsNXolXx9T89ABrqQO57du9sOVBS3hMaHp_Gy-gDRiGh19I_id47UMfYo_rlXYoxZ8edquLrBfL)Continue if Failed (if disabled, Sailfish will stop executing a test script after the first failed case and skip all the remaining test cases. Otherwise, the test script will execute all test cases in a script irrespective of failures);
 -  -  ![](https://lh3.googleusercontent.com/FAWCIRP3c3ywzlNahGEj-2ZTQ7ueSgMTZzp_4p7xfoueOxfhsMkaOtwOqw6CExHQwBGwGqqKG0tX)Autostart (if enabled, the test services required for execution of a test script will be started (and stopped after script execution) automatically. Otherwise, the user will have to start the services manually from the ‘Environment’ tab);

 - If the user selects a single matrix, the following options are available:
 -  - Edit the matrix in Sailfish editors: as plain text/grid editor;
 -  - Edit the matrix in an Excel table;
 -  - Launch the matrix for execution.

![](https://lh3.googleusercontent.com/SaxYNaMk00yaATU0JUK1j_cYCHYLi6sxktOD47MQFepsMJVbi9YAQ51l5LsTp6oNlzYdLNAulpkg)

 - Either the entire matrix can be launched, or certain test cases within a matrix can be selected and launched for execution (in the text panel opposite the script name);

![](https://lh3.googleusercontent.com/pnh3cufInfyknPJ4pDmVM22Dpv1tu00w9_MqTN9KA78gfe_07PxB8YIlnMZV6ZnBZF_aJBge8h9u)
-   View the list of matrices that have been run or enqueued for execution;
-   For matrices that have been executed, you are able to view an executed test case report. The report contains step-by-step information about the outcome of each test case and each sent and received message.

### 4.3 Messages Page
![](https://lh3.googleusercontent.com/9JHeiq0fCiS0MEwCy8A3nv21wqWqrEy_LelTG32mgM89RXzgMfijGgVSdyg14ffiIrXwIGRmgWvT)

The Messages tab allows the user to interact with the “Messages” table in the Sailfish database. The table is used for storing messages from all services. The working area of the page is divided into the following sections:

 - The “Wizard” and “Query” fields are used to create HQL (Hibernate Query Language) queries (more information regarding HQL is available here: [http://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html](http://docs.jboss.org/hibernate/orm/3.3/reference/en/html/queryhql.html));
 - The “Limit” field is used to set the user’s query limit;
 - The “Columns” field (when clicked) provides a drop-down list with fields available for showing in UI;
<img src="https://lh3.googleusercontent.com/sk0Ghyh_x63jOH6M7cgg8PID0R6t92CsqxuQIH4zcOywFMBR8WdrPz7BapLU1H-tWS9cZNHWhvbg" width="100" height="200"/>

 - The ‘Show/Hide raw messages’ button to the left of each message opens a raw message in Hex and a human-readable format.

![](https://lh3.googleusercontent.com/2VzEjM8VFKlrt0QwQ6UCa5EIJWq7FB7khL7YfbHZQCcxASR_ryUsZSliFpUmPCsVTJvKGjWOMDnC)

In order to create HQL queries using “Wizard”, the user should follow the steps below.

1. Click on the “Wizard” icon. The “Wizard” window opens:

![](https://lh3.googleusercontent.com/ZjWm11ifLgp_D0t2UOd0EITB4yRhhkRDO7w9zXgP97L6owXsB6Fu7R_X_oFWwRTeSoA5Tsx7PyZH)

2. Pick one of the two options available: “Add rule” and “Add Group”. “Add rule” allows adding expressions which are executed side by side. “Add Group” allows adding expressions which are executed in a pre-assigned order. Also, two operations can be used: “OR” and “AND”. To create a query, select the required options Add rule or/and Add Group in the upper right corner of the window and operations OR/AND in the upper left corner of the window (a single operation for all rules and a particular operation for every group).
3. Select a field in the table from the first drop-down list for every rule and group:

![](https://lh3.googleusercontent.com/MCHppxhdTgznTvD6FB_Doqi_0dOASpoaeB32uvXoGpw102tMcL8GIcPu04cA_AvqQUi7bzh0vztm)

Where:
 - Timestamp – the time when a message arrived;
 - From/To – the service/gateway the message was sent to or received from;
 - Admin – an administrative message;
 - Namespace - used for technical needs;
 - Name – the name of the message;
 - HumanMessage – the contents of the message;
 - RawMessage – a raw message in hex;

4. Select operators from the second drop-down list for every rule and group:

![](https://lh3.googleusercontent.com/2Y6keHaiynMS9klM7Zrgq-z5AivQzBZennlpqnl3l6MddRg3Ofl4puaDw3TVQV0OyLKNHvv400nY)

5. Enter a value (if required) into the last field for every rule and group;

![](https://lh3.googleusercontent.com/GaJj2H4j5Wkv-7SeW8_srbNCfmLNDK7zGuTGIxpiaX_nxGYwui-fDrzEupWxDX0teoMFTI8wqEUu)

6. Press the “Retrieve” button. The created query gets included into the “Query” field, and the messages in the table are sorted accordingly.

Example: It’s required to filter messages by Add Order (**NOTE!:** the message name should be written without spaces as a dictionary or script). The following rule can be used:

![](https://lh3.googleusercontent.com/DycXlHCTf4J0crIDDkuqVjQuymfb0sQMwSJCJyREOGqnJcBGszvPgGoH1cCazIfDQALuLDILednX)

Then, it’s required to filter AddOrder messages from the User1 service. To achieve that, add a new rule with the following rule using operation AND:

![](https://lh3.googleusercontent.com/yFy63jo5ZhM5alS7NZm6LHgZd6DpwdliBjGYBgithRGnRSKWnjwTKwxnndS9rXhB7YlASc-LRZzI)

After “Retrieve” is pressed, the messages are filtered by the following query: msg_name = 'AddOrder' AND from_service = 'User1'.

### 4.4 Download Page

![enter image description here](https://lh3.googleusercontent.com/QBKfcECNw2mDv4TUcBzy1ZC8ce_8LGsOll67szOybIvTTnbr4vFDWb_IojpqMBe7kq_nuzWV3xeB)

All folders that exist on the local disk  under <Deployed Tomcat<Deployed Tomcat>>/webapps/sfgui/  are listed here and can be accessed from the Sailfish  web GUI. The path to the folder can be specified in the “Path” field.

![enter image description here](https://lh3.googleusercontent.com/aZsCNFdfEONN2KOfQO6yQm2eKCMMgaPGxoa6CswT-s3QgjJNr1vnCt5jHhwHsqO6q4CkiAMuZG-R)

Once the folder is selected, the top panel gets activated.

![enter image description here](https://lh3.googleusercontent.com/6yjPWSEi9w9VkUK7Xo_1RyKvowJzlC74Du0VPfy8T5cpW330U_GvNiBPrzu4OMdPztZYf49c994A)

You can navigate through folders by pressing <img src="https://lh3.googleusercontent.com/zBZFHdvhICwHQL7L62Cuz5pjVKBTLuzwy-1yClICwDlClp-Z_vI6x7ZjOSPpuhNqmaqL689_R227" width="150" height="35"/>  to open the folder and pressing <img src="https://lh3.googleusercontent.com/MOBf5vfNCnTmO0b4kVW0UbbU5V_Dize2kDZujF9InRgisH9eCqMDQsUvVuareB4lZ-G1p192MVkR" width="150" height="35"/> to go to the parent folder.

It is also possible to get the folder size by selecting the folder and pressing “Get folder size”. The size will appear on the right side of the selected folder in the “Size” column.

![](https://lh3.googleusercontent.com/2LLBs9InXgefluGpRwfixBZVYaHmQ_0pIK7UY9mTx2POTI6V__QtRkha-YKlAaMIlp2of1OZZNxx)

You can download the selected folder as .ZIP by pressing <img src="https://lh3.googleusercontent.com/tnUn22ULUeSdJuLDCeGnxTFBH_Ul10HPs7H-Qe-iSq_TZ3Hm8zTy4oWtuZLh1sl28XFtQAbn3Umf" width="40" height="40"/> or download selected file by pressing <img src="https://lh3.googleusercontent.com/WGsG66us2hAZLj6R1zAGs7yaFJgJJNVoA_eZnXItptr2fZgRUzDHAUMbNXzh_Qo5b0-RZSmAiChW" width="40" height="40"/>. To show file content, press <img src="https://lh3.googleusercontent.com/h4yX1pOmzhl66AcHVhogYjRij0h-QTxYNOPRfmiKiLrfXJhMMeBdbcyRHfI9XQaH5pRA46X6it8y" width="40" height="40"/>.

Note: Logs of Sailfish  services can be found in ‘\logs\services\<environment name> path’.

## 5 Test run results

Each Sailfish test script executed either automatically or manually will result in one of the following:

-   Initialization failed (if Sailfish was not able to find a java source from a script due to wrong syntax);
-   Run failed (if at least one service was not started by the “auto start” option);
-   Passed (e.i. all verifications in the script matched the expected results);
-   Failed (e.i. at least one verification in the test script did not match the expected result);
-  Conditionally passed (e.i. at least one verification in the test script matched a result that was marked as a known issue in the system under test).

In each case (except script initialization failure, which will only provide an AML error), a detailed report will be generated automatically and stored in the default Sailfish ‘reports’ folder (the default location is <Deployed Tomcat<Deployed Tomcat>>\webapps\sfgui\reports).

The report can be accessed either from the Sailfish UI ‘Test Scripts’ tab (the panel on the right) or from the “Script Run History” section of the Sailfish UI ‘Statistics’ tab.

The report can be downloaded as a .zip archive to the hard disk and browsed offline as a standard HTML file.

## 6 Test failures investigation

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







