## 5 Sailfish Web UI

### 5.1 Environment Page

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
![](https://lh3.googleusercontent.com/YFASc1iFum4UtdWdXBKWl8O4nDLOG74pkGUdiUfWlANcoygEVgWFlGraPSKTNC1vUbxzKvmlN0g1)
![](https://lh3.googleusercontent.com/UO-xHqkVqVFWxT0QXU6VRBFe5xPDBYAxk0jmuUoEWP9STYZWY6AzfhalM0sCFnqbCcHm42wENh11)

Once the environment is configured, the connection can be started by pressing “Start”.
![](https://lh3.googleusercontent.com/EMvgTXe5rlzrQROp7tDEEUKipQcwk-lOS5mSAd-vDgQ4Dn2zeRaaBuRDFphuEu89G4V1F2kk5ob9)

If it is started successfully, you will see the “Started” status.

![](https://lh3.googleusercontent.com/UO-xHqkVqVFWxT0QXU6VRBFe5xPDBYAxk0jmuUoEWP9STYZWY6AzfhalM0sCFnqbCcHm42wENh11)

If the connection configuration is incorrect, the status will be ERROR.  
If a connection can't be established at the current time, the status will be WARNING.

### 5.2 Test Script Page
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

### 5.3 Messages Page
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

### 5.4 Download Page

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

### 5.5 Dictionaries Page

The Sailfish ‘Dictionaries’ web page allows updating and changing the interface dictionaries for Sailfish services via the web GUI if there are changes in the interfaces (due to a new release or a bug fix).

To load an existing dictionary, click on the dropdown menu in the top left corner and select the required dictionary. The right part of the page is dedicated to the fields, while the left part is dedicated to the messages.

![](https://lh3.googleusercontent.com/WWED7wIuSrbKaEpj0A_x3XVMEga4BQ8k57d9bgeCntV-uKJUWxkhABLsqgdG193StXm-pzp0Ebkg)

The user can search for a certain value, update it and add it to any message, e.g., select any field, on the right part of the page. Expand the attributes and values of the field by clicking on the left button.

![](https://lh3.googleusercontent.com/Yb-UodhNwoyF0xAnSNzMlHaHM01meC_XAk3IQLLoz3IpwEnww87c0Tr9h2AuUq75DIHT2pFdpHYd)

Then, the user can update, add or delete them. After that, you can select the message on the left part of the page, where the updated or the added field should be included.

The user can update messages as well. A new dictionary can be created using one of the two ways described below.

#### 5.5.1 Dictionary Creation Using Sailfish GUI

1. Close the dictionary if any existing one is already loaded by clicking on ![](https://lh3.googleusercontent.com/ifohJQSqQXg8iVLof6gFJdRpkomP_yR5aZILMS5t5yihWDeK67sNbxhFHLLj4s0hUU-3SyDn0Jpw) in the top right corner.

2. Click on the “New” button.

<img src="https://lh3.googleusercontent.com/eU7dFwzgDVxpLPvE-8jKhdHefa0lHucdj_ZEyOAZ31IKH5XT9wfibCbCJiwoMrzQFrRq956plRfJ" width="225" height="200"/>

Empty fields and messages areas are added as follows:

![](https://lh3.googleusercontent.com/lLHLZ5ypgCTnp3cx2qBi8rwgg0zxslQePPtslbkt_I0dwhmWUULvGW4JbRjnvxdzvO9w-fTiMf9G)

3. Add messages in the left part of the page as per the interface specification documents.

a) To add a message, click on “Add message”. In the window that pops up, specify the name of the message (**NOTE!:** the name should be written without spaces and it should be unique, e.g. NewOrderSingle) and its description and press “OK”. The message is added to the messages and can be seen in the left part of the page.

Example:

![](https://lh3.googleusercontent.com/W3O81foo5WJ1NKBzM_Kn0l_qtR1aoAz2zl7ShEvtL9T6qEEPBPbVPH7Ob31deGbXMTVcbuaxB0ho)

b) Expand the message by clicking on the left button and add attributes to the message (if required) by clicking on ![](https://lh3.googleusercontent.com/fISW1m--r0R15nq5nTGF8TLWn-9GUXp2z9tAGMeetucmgyVR-Q-0d831ukdAZUS0G7e9wYvh_VdF) near the Attributes:

![](https://lh3.googleusercontent.com/YlXvI2Ar7VR0vtQjdOGr8jxLFVKMcD9OTZFmGWGWBh9ADRbs6G1M9cj5e3UpiVYyVMIHAvh5am3W)

c) In the window that pops up, all fields are mandatory:

<img src="https://lh3.googleusercontent.com/FoRdPvmfAR59e4cNhxXiGvMiTzVHwTewCPE1gtQcgpwELDRtBjdsRvL8YiJb4bl_barWuwxuCcrj" width="300" height="140"/>

Where

 - Name (**NOTE!:** the name should be written without spaces and it must be unique among the names in the field);
 - Value should be applicable to the specified JavaType of the attribute;
 - JavaType - data type which can be kept in the field;

4. Add the fields to the message based on the interface specification documents.

There are 2 ways to add a field to a message:

1) If a field has a limited quantity of values, it must be displayed on the right part of the page and it’s better to include it there if the same field should be added to several messages. Then, add them to all the required messages. To achieve that:

a) click on “Add field” in the right part of the page to add a new field.

<img src="https://lh3.googleusercontent.com/7-K6_d1YDKcOeEG3fKKsPyfyyQLU1b6p19BC1GlyP4h7X7Qcf6stTgug-0ft0Sg3-KEcyqQG3dpb" width="320" height="215"/>

The following fields should be populated in the window that pops up:

 - Name – this is a mandatory field (**NOTE!:** the name should be written without spaces and it must be unique among the fields in the right part of the page);
 - Description – this is an optional field;
 - JavaType – this is a mandatory field; this is a data type which can be kept in the field;
 - Default value – this is an optional field; it will be used if a value in the message being sent is absent. If a field does not have a default value, any value applicable for the field type can be specified. Otherwise, only one value from the ones specified for the field can be used.

b) After populating the fields, press “OK”. The field is added to the fields in the right part of the page.

Example:

![](https://lh3.googleusercontent.com/AIqP1evuHr5Q5jNTWKRHrdxTjOf1k_IUAu5YgAwy2mn8_OOQ-8saqVs_NLm5oMgqYKgyKX4HtC1e)

c) Expand the field by clicking on the left button and add attributes and values to the field (if required) by clicking on ![](https://lh3.googleusercontent.com/rBsJto7bpMlpe3XOndyr02rsaUsJwUQsO9LyjKzhfGbGdWoPlOXb8CPD8F_WpX1--O_1U9Ke8NO8) near the Attributes and ![](https://lh3.googleusercontent.com/rBsJto7bpMlpe3XOndyr02rsaUsJwUQsO9LyjKzhfGbGdWoPlOXb8CPD8F_WpX1--O_1U9Ke8NO8) near the Values.

![](https://lh3.googleusercontent.com/MNLbEMhXuOFlEXT-GWgU_s3naf90LS7pgGM1FGSvivjTF5TsFXlYTR5Po6nhTbJg9c13tcy2R1X7)

In the window that pops up, all the fields are mandatory and should be specified as described above.

d) Include all the required fields listed in the left part of the page into the messages.

e) Select a field from the right part of the page and a message from the left part of the page, where it’s required to add the field, and press  <img src="https://lh3.googleusercontent.com/6BP_EiyIm9jrOREEcpMV5iU-Qt3hOV_ErU9UCPzzyfogzXcHQrpPnnYIXctk6cZLiBSvM-KckVgB" width="30" height="30"/>:

![](https://lh3.googleusercontent.com/-tjcVvvdamw2aOKqjLBrmb5Gz8W7UlaxsJyeVFaW8Ew0JLW2SiafpBG2DANwsGPomI-CdYY4Yxjd)

f) Populate the fields in the window that pops up (if required) and press “OK”.

<img src="https://lh3.googleusercontent.com/eyk5cghsUyt5vWAkDK9VBrRvWifDxndVlskw6Q8dRE6LZg6UHPzLdGOGD6ohpCVQY_v8taPeqmK7" width="400" height="280"/>

The field gets added to the message as a reference field:

![](https://lh3.googleusercontent.com/gdUC4csK2aaaAiMR1t400S-Ef3WzoHD2f_OTKekjl48U_29lTLVeUc460524HTl9bRErNWWyIeXY)

g) Expand the field by clicking on the left button and add attributes (if required) by clicking on ![](https://lh3.googleusercontent.com/4UiZ_6Z8KhDHIErrGglWV1AOoykKeTkHOYQkL_fQlKs2tnL-B4qUabKtMRshpmiEzGfPjhiCF9y3) near the Attributes (**NOTE!:** all fields are mandatory in the pop-up window, as described above).

![](https://lh3.googleusercontent.com/bjTrdrHho5bfXX3qhFa6nLRi9kvgRQJ7OP88UncOK9CSwPgpJNVWAg1z_hAGWBnZM75o2hRbLsFn)

2) The second way is adding a field straight into a message. To achieve that, perform the following actions:

a) Select the message and click on “Add field”.

![](https://lh3.googleusercontent.com/C8pb9ctDcK7KJN9XBg-HLqJ2D-mSm_tKLJuWjEp-d0aXCvt4n8rqGfVmil3Mu6KUMG9pbXOjPqWC)

b) The following fields should be populated in the window that appears:

 - Name – this is a mandatory field (**NOTE!:** the name should be written without spaces and it must be unique among the fields in the right part of the page);
 - Description – this is an optional field;
 - “Is required” is ticked when it's a mandatory field of the message;
 - “Is collection” is ticked if a field can contain several values;
 - Type – this is a mandatory field if Reference field is not present; this is a data type which can be kept in the field;
 - Reference – this is an optional field, a prototype of the field from the right part of the page, from which JavaType, Attributes and Values are inherited.

<img src="https://lh3.googleusercontent.com/nZEvmrTNcdtjT5quL2IPyixhT7BsfAP__InTeEqv9Gl1cnL51GrioLhxLEWBsNLqk53YtyFsqMce" width="400" height="300"/>

c) Then, add all required attributes to the field as described above.

**NOTE!:**

 - If an existing message should be included as a field of a message, select Type = Message and Reference = Message name which should be added;
 - Fields should be added according to the specification. To change a field position, select the field and use left-hand arrows of the Messages area. The numbering starts from 0.

5. After creating all required messages and filling them up with required fields, save the new dictionary by clicking on “Save as”, fill in all the fields in the dialog window and click on “Save”.

**NOTE!:** Don’t close the dictionary while adding messages and fields, since changes won’t be saved in this case. Alternatively, save your changes regularly.

**NOTE!:** The name of the dictionary should be unique.

The new dictionary will be available right after it has been created. If a user is updating the existing one, it is enough to clean the cache by pressing <img src="https://lh3.googleusercontent.com/evpI4SjAfRge36ywiZk4_eETOYICH09G5xiu1ELaDCKq4jlfBFZthToJQZr2WPDSvr104fKbXKE5" width="100" height="40"/> in the same browser tab where the dictionary editor is opened to ensure the dictionary works properly.

#### 5.5.2 Dictionary validation

To validate the dictionary to make sure it matches the service that the dictionary is used for, do the following:

1. Choose a validator which matches the service the dictionary is used for:

<img src="https://lh3.googleusercontent.com/mvZlzNSjnVeRIl9_1dve01vjqiGmFpoHeQo4a_T7IFxm47SYAhmsyNofth6voPLDgFX2Is_LTFzG" width="220" height="280"/>

2. After selecting a validator, a dictionary will be checked with the validator right away. A pop-up message appears, displaying errors, if there are any.

3. All elements with errors will be highlighted in red. A message with the explanation will be shown if you hover over an element.

#### 5.5.3 Dictionary update

To update a dictionary, do the following:

1. Move to the “Dictionary” tab and select the required dictionary under the “Select dictionary” dropdown menu.

2. Change any messages and their fields in the right and/or left parts of the page.

a) To change attributes/values and other parameters of the message/field, do the following:

 - Click on the left button;
 - Click on any field and overwrite the value;
 - Click on “Enter”;
 - To delete attributes and other parameters of the message/field, click on [x].

b) To change message fields, do the following:

 - Expand the message by clicking on the right button;
 - Change attributes and other parameters as described in the previous point;
 - To delete attributes and other parameters, click on [x];

c) To remove a message/field, select it and click on “Remove”.

d) To add a new message/field, click on “Add message/field” and refer to the relevant actions described in the dictionary creation section (steps 3-4 of Method 1).

3. When the above is done, click on the “Save” button.

4. Clean the cache on the browser tab where the dictionary editor is opened to ensure the dictionary works properly.
