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

### 5.6 Help Page
![](https://lh3.googleusercontent.com/jWeTF9jupECV6JW8TdAVCTVbYCq8b9gvS9c3i3pus_r5RDesaL9Y3wwmszvq6ubcJ-c2R9Fha-Vz)

The search form with searching options and plugins installed is displayed in the left part of the window. Each plugin contains the following units:

 - Actions – the available actions with their description;
 - Dictionaries – the available dictionaries with their structure description;
 - Services – a list of services available in the plugins, organized by name;
 - Languages – the supported matrix languages;
 - Matrix providers – the implemented methods of loading matrices to Sailfish.

![](https://lh3.googleusercontent.com/Oks3n8uUwt4jl0sGH9kfTAAnrILmlL5OuFB4HJbCHbFSzMpXYxpkGyMA0wyqabU_X_0gqMPwNp5N)

You can find help on the Actions, the group types of which are listed below:

![](https://lh3.googleusercontent.com/tO_I9brd3luC4Xmq3Hgz4uZ6BINjV1qNlrIqQdCJbe0aabWBbweQvYt3GYJGsdcFGey3gl2djEL7)

 - Common Actions – a set of basic actions for performing simple tasks;
 - Fake Actions – actions that emulate receiving fake messages; these actions are used in automated testing;
 - Service Actions – actions dedicated to operations with the service;
 - Test Actions – actions dedicated to interaction of the Sailfish service with a remote system.

By pressing each of the Actions, you will see the method information and other details in the right part of the window.

![](https://lh3.googleusercontent.com/nR2RFqljKzs7OWoP4X9pFMMNpVMQGu1wqYH33ZqVEdcvzqJwX9ZPRBUQ_npdlqfg6rztEM2ZkyC9)

On the Sailfish Help page you can also find tips on how to use Date, Math and other Utils.

![](https://lh3.googleusercontent.com/mkLjteR5fRMNIUde4DR5GNi4EnYYKMyxQL9hlj4bbCB3O3nVVVTopwavfEiommRwCqWnQCHc82aB)

The implemented dictionaries are listed as follows:

![](https://lh3.googleusercontent.com/yAm2kUDZcmM_j-t_tvoAnRAhsvSYyzfajkT3jPZKlepcDrshzaO5qwLad-lmENQmpQ8fzuzeQbX8)

By selecting the dictionary and the message, it is possible to see Help on each of the fields.

Example of Help on a MessageType Field:

![](https://lh3.googleusercontent.com/OU5LKHIiFzycnDZDuGZSefUJae8pl_ETHAZQ9ZR3Kum0xpgBnYSz93zLrwBLSCS1VxuCGfpBJwfs)

Clicking on a particular field gives the option to Copy to clipboard by clicking on <img src="https://lh3.googleusercontent.com/KqfYjPNKtQ85zKzGEVNLCC8_TA_ckE8tQSfVHe1sdBKfXyASV3ufQr_1-m5Qkns6KuLQM60Wpguk" width="200" height="73"/> and the option to Set custom header by clicking on <img src="https://lh3.googleusercontent.com/PAwSblNyUD41LEHbEvtHciqnNDSPxatBdWdlwuzMe79tBcWM0d7P4-aM3nWePOAcIMdbWKrCez3A" width="180" height="75"/> in the top right part of the window.

Alternatively, you can type the name of the action/message in the <img src="https://lh3.googleusercontent.com/oTdWRq1GxBrH4Fc9KL6_jPoV4Nv0T_SvzgsDCX3lVfVz2iwm9H2Jj_pp-de9h6XhrPp7lrHHe8zt" width="425" height="55"/> field in the top left part of the window to get a help window on it.

By clicking on <img src="https://lh3.googleusercontent.com/qbgrlhkPaQVjvOAAVLkrCwmayGXplwHrMK1I1jVwe3ECqXSb8H38K05efApDuUW4EXkXA8PapxNL" width="30" height="30"/> you can choose the search parameters.

<img src="https://lh3.googleusercontent.com/Hdyq3nMywl6pHc82JBvNgnDvHHjMdE14SPJvvjAgmEzjiCjL878hYNeckrJy0bfFVcCzHLdbc1Yk" width="430" height="156"/>

Example:

![](https://lh3.googleusercontent.com/plGAJfAZnrlym2FW3jdiwkMPg-_yyX6imHggJmvzDtYOE90ewl8VWy493CFAkYfBUU4DuvP3dY7o)

The list of implemented Services can be found in the left part of the Plugins window as well. By clicking on each of them, you can see the Service information.

<img src="https://lh3.googleusercontent.com/CsNkR3uRsCysOpaYWVu022MUesvPaThAZWJOxmCed1jFucK0U3tYsxpymOeKiwwqz-TUV0T5ihsg" width="210" height="180"/> 

There is also Help on Languages and Matrix providers.

<img src="https://lh3.googleusercontent.com/Ff6PgvbXMoUH82Cc4l6uCy-fgSLwrGg1soJQk0bsIwugEa_OT7IapRDMJss268IGnwAmVQusZrvy" width="178" height="100"/> 

### 5.7 Configuration Page

The “Configuration” tab contains the following sections:

 - Update Version – contains the update settings and information about Sailfish components;
 - Database  – contains Hibernate settings or connection to the Sailfish database;
 - Logging – to configure logging. The “Clean” button will erase all messages and service events from the database;
 - Workspace – to configure workspaces;
 - User Events – contains information about user events/messages;
 - Statistics DB – to configure the Sailfish  statistics database;
 - Flight Recorder – to make a profile recording;
 - NetDumper – to record pickups for network traffic recording;
 - Machine Learning – to get machine learning data and analyze execution reports;
 - EMail Notification – to send notifications with execution results to the user’s email;
 - Cleanup – to perform cleanup of reports, matrices, etc.;
 - Big Button – helps to run several matrices on different instances of Sailfish, which are connected, and send execution reports to the main one.

#### 5.7.1 Update Version

Navigating to the Configuration Page, first the Update Version tab with the relevant information will appear. Here, the list of Sailfish components can be observed.

![](https://lh3.googleusercontent.com/c1OjfYvMoXliZtzfLQ3o4dC_ZmqZmEYA2bPzdr6MITWh9lv6U9yuiljKCnzXVQEfiwGo3UUtbZOA)

#### 5.7.2 Database

In the Database tab you can find the current status of the Database to which Sailfish is connected, manage the hibernate settings and perform the cleanup of the Database removing all messages and service events.

These settings are used for HDD storage of the db type which is configured on Workspace -> Storage Type.

![](https://lh3.googleusercontent.com/FRg3T6RNghscK5nClLeHio-Yqg2rV9DAUnGDkVTBDZ9DUu12amJJ2mVO3WSrE2lnHFDy0Qwnrn6o)

Note: Only one Database can be connected to Sailfish.

#### 5.7.3 Logging

In the Logging tab, the Log configuration can be changed.

![](https://lh3.googleusercontent.com/-1OCFALmJRazEP3TlF_x3Rq-cngNp-CUaMWSdsqZ-h80tLtavM30mx_dR7IylnDwappzlyYmTOvT)

You can enable individual appenders for services by ticking the corresponding checkbox <img src="https://lh3.googleusercontent.com/Tug4BP1bj_kWOVwKj_5-IQ_60nLKB_hcUwEmhwboUESIZ2Oeu0xXpWBib0iJSIVOP6pL-ZjCgkm9" width="300" height="42"/>.

In the drop-down menu, it is possible to select the Individual appenders threshold.

<img src="https://lh3.googleusercontent.com/8jv9waIKXe7RliSkRGR_nrg8IXXlgdPDzsKvoROAM9EDFZFB6iPVYJz6V-DFHW4JHYfgnaB933bd" width="331" height="250"/>

In the Loggers tab, you can either configure the logging level for all loggers at once in the corresponding drop-down menu or change this setting for each of the Logger.

![](https://lh3.googleusercontent.com/uIkKWFwyChkpSLaXhyrgMjvZp-sx449ltHijGSYp3FhP1OWeicjwkSCWfG4lo7FXHLw1gzA5nEvS)

By navigating to the “As text” tab, you can see the same settings displayed in the text manner.  

![](https://lh3.googleusercontent.com/oGb3tocS2i6qlXW6MORmKk0Z972CXgLk4PJRLAi_Ft8MwHaedWsC0NHr7OvYCjsQjaivCJ7Uv3Lu)

You can either Apply <img src="https://lh3.googleusercontent.com/omKE8ox2gIKm5oQ4ggjprDhJOOvi2IgDbb2B_QETJBsQafaUFz99DHp4JWNNeXtXow9dIEM-zGQ3" width="140" height="45"/> or restore the settings <img src="https://lh3.googleusercontent.com/wFeV9xtiB5QQ4HLSHkj5vAUTqawOUQ0Y_wJ3Bl5AfBJkpb8gmITt2MFxIrqYamf2XHX1OQMP-5aG" width="150" height="42"/> after making the changes.

#### 5.7.4 Workspace

Sailfish workspaces allow you to keep the main Sailfish distribution, user configurations and dictionaries separated. This makes it possible to upgrade Sailfish or dictionaries leaving the user files as reports, matrices and database connection settings unchanged. Among single project needs, such customization can vary, and it was decided to introduce several workspaces.

The environment settings which can be changed are displayed below:

![](https://lh3.googleusercontent.com/0OX1-JC3KziJPjasXZsDcF5ff7vJik6jUJsItE-mBOcGG34GOTJNUO0cPWtLZbx17hwK4gHjzJGd)

 - **Notification If Services Not Started** – is used to notify the user, before matrix execution is started, if the services specified in the test script are not started.

This feature can be useful when running the test scripts manually, because it allows to take an action before the execution is started.

If Notification If Services Not Started=true, and at least one of the services specified in the matrix is not started, the execution of the test script will be on hold, which would be observed on the Test scripts page in the Reports, and on the Matrix execution panel the user will see: ’The following services have not been started’ (not started services will be listed). The user will be able to move to another step, continue or stop the execution.

 - **Max Storage Queue Size** – maximum MQ volume capacity in RAM for saving messages in HDD. If the memory is full, the arrived messages will not be stored. These messages will not be displayed on the Messages page, neither in the ‘All Messages’ table in the report and will not be found using the retrieve action. MQ overflow can be provoked by the arrival of a large number of messages. The ‘Max Storage Queue Size’ functionality allows preventing JVM crash with OutOfMemory error.
 
 - **Excluded Messages** – messages which will not be stored in the DB, and the user will not see them in the report or in the Messages page.

The excluded messages must be listed separated by commas and must have the same names as the ones set in the dictionary.

This feature might be useful for messages like Heartbeat – this will allow to decrease the size of the report, thus, saving memory, excluding undescriptive messages.

 - **Fail Unexpected** – the setting that allows the user to set up the default value in the #faild_unexpected field, which sets the way of comparing the messages, for example, in the receive action.

Possible values in the #faild_unexpected field:

N or n – only filtered fields are checked;

Y or n – all fields in the message are checked;

A or a – all fields in the message as well as the message structure are checked.

 - **Comparison Precision** - allows to set up the default sensibility of numeric values with a floating point. The values are considered equal when their absolute difference does not exceed the set value.

Comparison Precision is considered when Receive actions are executed and can be re-set up using the Precision application function.

 - **Matrix Compiler Priority** – is used for regulating the priority between the Matrices compilation and the rest of the actions: start of the services, matrices execution and general Sailfish processes.

Integer values have to be specified: 1 – minimal priority, 10 – maximum priority. By default, 5 is used.

 - **Store Admin Messages** – the setting that allows the user to store or not to store admin messages in HDD storage (e.g. messages for creating, maintaining and closing the connections between the services and the target server).

If admin messages are being stored, they will not be displayed in the report or on the Messages page, and they will not be obtained via the retrieve action.

Not storing admin messages will save the space in HDD storage.

 - **Async Run Matrix** – this parameter is used for changing the matrix execution mode.

false – sequential execution (only one matrix will be executed at once);

true – execution in parallel (this mode allows to run up to 3 matrices at once, unless the same services are used in these matrices).

 - **File Storage Path** – the directory where the files which contain all the sent/received messages are stored.
 
 - **Storage Type** – this setting allows to set the type of HDD storage used for the long-term storage of the received/sent messages.

Supported storage types:

file – for each message, a separate file is created in the directory specified in the ‘File Storage Path’ field. This type of storage is recommended to be used when opening Sailfish for a short period of time: to check the connection to the test system, to run a smoke test, for demo demonstration.

When using this storage type, the user cannot query the messages on the Messages page.

db – messages are saved in a Database. The DB connection should be set up in the Database tab. This storage type is recommended for long-term work with Sailfish.

 - **Relevant Messages Sorting Mode** – this setting allows to change the way of displaying similar messages in the failed actions of the report.

Supported parameters:

ARRIVAL_TIME – similar messages will be displayed in the same order as they have been received by the service (by default);

FAILED_FIELDS – similar messages will be displayed in the report sorted by the number of failed fields, from low to high. This function is only supported in an HTML report.

**NOTE!:** Changes of the following settings will be applied only after Sailfish restart:

 - Max Storage Queue Size
 - Excluded messages
 - Comparison Precision
 - Matrix Compiler Priority
 - Store Admin Messages
 - Async Run Matrix
 - File Storage Path
 - Storage Type

#### 5.7.5 User Events

By selecting the Priority from the drop-down menu, it is possible to see all the related events.

<img src="https://lh3.googleusercontent.com/X3GEV4gm4qi_fvDCNKOyZYTj7BINflzXcMiaXqt3mVKXBmullhE9SPznkBhz1COOGnF9J1QHKQUp" width="180" height="206"/>

The messages will be displayed in the right part of the window.

![](https://lh3.googleusercontent.com/KpeEHVsRXnKJfhE_Xgh16WtrQjoidQiUTPwArZyk0YC94bamuFom4pS41u6vsMPQwPv23ZjjkSKr)

#### 5.7.6 Statistics DB

The collection of statistics allows to accumulate the test execution data, as information about matrices, timing, fails, etc., which allows the user to make test analysis, such as:

 - Monitoring of the current work;
 - Test runs history revision of each test case (which can be found by its unique #id);
 - Analysis of test execution reports;
 - Test suite runs comparison.

To save the information about matrices runs, a separate DBMS is used (MySQL and Postgresql are currently supported).

First, the user has to create a DB using one of the create_mysql_statistics_db/create_postgresql_statistics_db scripts, which can be found in the Sailfish core distributive, DB folder; or set up the connection to an existing DB from Configuration page > Statistics DB tab in Sailfish Web GUI.

If the user tries to connect to a newly created DB or a DB with the schema version below the current one, it will look as below.

The user will need to migrate the newly created DB.

![](https://lh3.googleusercontent.com/8xwh9HohpPyBakHh9Mr8k6IsL0XlWTav13Wbu4WAOpyF7-jGT-MzJKOQ19cz9qyN5W5g39Q_TemU)

Then, the user can change the Statistics database setup on the Sailfish Configuration page in the Statistics DB section.

![](https://lh3.googleusercontent.com/aiwDkQ60jGOgEPUzSIUKeThtX8jArUJCFdp2KcfWS8RRVtUY16v_CK-l9rrwb78w184HO1QKVuam)

Check the "Store matrix execution statistics in statistics DB" and press “Apply”.

<img src="https://lh3.googleusercontent.com/sW5_3KnJ_bZwEPGNvjxAJLZVlkQ1O9WYPmWYFR_7hQeNx4by0yBkQHMravmlSkXBqS9jtnLGewks" width="374" height="49"/>

You can also remove all the messages and service events by pressing the ‘Clean’ button.

<img src="https://lh3.googleusercontent.com/LrIAuzRYG3LCDQFwNfeJDYLHF_myzKjf5s4peFgQoY1WgHc8Nq0o8-ryw4oJw_ZCJT7DsGumjG9U" width="300" height="122"/>

**NOTE!:** Several Sailfish instances on different hosts can be configured to use the same statistics database. Thus, all statistics from all configured hosts will be aggregated in the same database and can be retrieved from different hosts.

#### 5.7.7 Flight Recorder

Flight Recorder is used for profiling recording (how many files have been run, how many resources have been spent, etc.)

Note: Flight Recorder is currently being incubated.

![](https://lh3.googleusercontent.com/2CB57NU7PjzbfgUnzlg9tDeeboKAL8eCzvBPOfuvwRlNTydrbZNEXapcLBfZ1Hpblj1XcoXIjBgF)

#### 5.7.8 NetDumper

NetDumper has been developed to record pickups for network traffic recording.

NetDumper has to be connected to a specific REST API instrument which is integrated into Sailfish before running a matrix, so that the network traffic is recorded. Pickups are attached to the execution reports.

Note: NetDumper is currently being incubated.

![](https://lh3.googleusercontent.com/caRuYFM5zJqz9Hal1u96QF9oEYaLLPvQ5ms_l8SLrBEJ5Hw0VlWQcQLglQjS4T10SW4O03Hp1_Ao)

#### 5.7.9 Machine Learning

The machine Learning functionality is used for getting machine learning data and analyzing the execution reports.

For analyzing the reports, an additional plugin must be integrated into Sailfish; the plugin depends on the project/client, etc. This plugin is developed based on the existing reports of a team and the logic of failing or passing the actions. Before this plugin is developed, test data should be collected.

Ready to receive the training data functionality – is used for collecting the test data, which, afterwards, will be used for the logic to be integrated in the plugin.

The status of ExtensionML shows if the plugin is integrated into Sailfish.

![](https://lh3.googleusercontent.com/K9wSlhMfiq_jnKaOCL0MKC6dbm07fbz2BNvFjNH4U1If0r1BfJyM2dv2NGr1KbGeU2Zxm8aCwlc7)

By pressing Download ML dump, a .zip archive with training data will be downloaded.

#### 5.7.10 Email Notification

On the Sailfish Configuration page in the EMail Notification section it is possible to enable Email Service by ticking <img src="https://lh3.googleusercontent.com/vZKKGP9qE6ctNPtEdxhmlAvqGO-rUWSO9_NNIr1-ykGfVXkIj66_bScvV5XJ56KyJLHmOs3NuLyT" width="180" height="50"/> checkbox and change the email settings.

Email Notification functionality is used for configuration of sending notifications with the execution results to the user’s email.

1. First, Email service should be set up.

Example of Email Notification setup is shown below:

![](https://lh3.googleusercontent.com/ckpmu9Y1QR81yI62PowpVDH1SULxXH-k1W3iOw3NlqGnuWU-6MyiGmsGs6DKoOn4nqaON8qA3QD_)

2. Then, the Big Button notification should be set up.

Example is shown below:

![](https://lh3.googleusercontent.com/hpODK-yP8dBAqGqZv8wAoBQF4XqV4sN7UmT0UHtvfA0i_7OEbPmEVEgtlST11sXCETvFY9tocKq1)

3. In Big Button config, the “send_email” action should be specified in the “execute_on_passed” and/or “execute_on_failed” and/or “execute_on_conditionally_passed” columns.

Example:

![](https://lh3.googleusercontent.com/w0ZZs3ItODGKR6hDQkYa1xjrREFGMd7TRd7ASkWTGEEl4XbXAqYi8jdWIb7vvGmujrak3YiGfhra)

4. After running the Big Button config, you will receive the notification.

![](https://lh3.googleusercontent.com/xWtjHZWwIW-maJs9c15zNGZgbDxDYxy7VSNDPyWRNllIjIF9-P0TAJb6HCdcaG69TAO6ZEeeLWc8)

#### 5.7.11 Cleanup

Cleanup can be performed in the Cleanup tab on the Sailfish Configuration page.

First, select day/time from which the cleanup should be performed.

<img src="https://lh3.googleusercontent.com/1hQFnJO7ryzpD_piXM83k6DNgTQKUbMYkLhwu5r28-gM_bGH9kH0tRMbLCQ3HoafiIqNckjyV0tQ" width="400" height="350"/>

Then, tick the corresponding checkboxes depending on whether you need to clean the reports, matrices, etc.

<img src="https://lh3.googleusercontent.com/YXW8mso39i19ThtF8QXvpi_wY4dldJ_mGSt6fbaDBSY84YxwC1MdyVNqnTT8TFZSmcG4Osjmf4JQ" width="480" height="440"/>

Once ticked, press <img src="https://lh3.googleusercontent.com/pQQikeG5Ie2LjNM-XaTyibEJfmzWjjsZsZOPL3yPz0ByqQIRqETUy9vXUa_2UlVIAd49YBUIgT-v" width="150" height="88"/> button to perform the cleanup.

#### 5.7.12 Big Button

Using Big Button, the user can run several matrices on different instances of Sailfish, which are connected, and obtain execution reports on the main one.

![](https://lh3.googleusercontent.com/RW65x81t2rfQ49uI06z-MVbHjBgX1NcqFklumxjI0O5DIHeNfRE-EyzKstex6TKyWD9gCFOZVLWs)

### 5.8 Big Button Page

This is the page for automated execution of a structured test library.

Big Button functionality allows the user to run several matrices on different instances of Sailfish connected between each other and obtain execution reports on the main instance of Sailfish.

![](https://lh3.googleusercontent.com/lQa-d5tLYMWKQ17dEw-UerO7UcHmO6LqAaJ-xJR5l9WgfIXPmqQAVdhL1eZdQHKaaHK0A05AoT7p)

For working with BB the user will need:

- to have the BB configuration in .csv format;
- one or more started Sailfish instances;
- to have the library of scripts and services for the workspace.

Main possibilities when working with BB are the following:

- individual and general setup of the parameters for the test set run;
- monitoring the test execution on several instances of Sailfish and changing the test script execution order, in case of unavailability of one Sailfish instance;
- collection of the statistics on test runs on all instances of Sailfish;
- REST API supported.

First, the user should load the configuration file from the local machine and, then, press Submit button.

![](https://lh3.googleusercontent.com/96Xqms1mOb_2fmsI-1ZFQrigPdfrgXduPKGVMNYqNuEEZYDO-7wLKcRrvGOD5Hc4GPg3twMtM1WA)

Then, the user can proceed with the execution of the script by pressing Start.

![](https://lh3.googleusercontent.com/RYtg3z1aaqGJltPy6jEWnEh8gYsb0YbEO8GQ5uGVjjb0Yt0CdrISot9vZIYq-kDJ5ETmUAkG4Lwo)

After the Start action is chosen and before the execution starts, a dialog is offered to the user requesting (optionally) to clean old data such as Sailfish logs, BB execution reports, etc.

Note: In case the user presses the Never button, once the corresponding setting in the Big Button tab in Sailfish is changed, the pop-up window with pre-run cleanup option will be shown again.

![](https://lh3.googleusercontent.com/Ltbq_DqdEp2z6mubKIb7vPu3BE1wSb4nbruMr5zwGNdVukuUdeq35bQjViBdQyxZWpreqgGnssAf)

The process of running the BB test script will look as below:

![](https://lh3.googleusercontent.com/9uQQ2wsOES3oebISJEd7_YiRCp-eMSFw6SnTRK_qk5e9V8eCfppAR06Ex9PgWU6XMMldia13dxpA)

Once the execution is done the Big Button execution status and the results can be observed.

![](https://lh3.googleusercontent.com/DkWLv8q3xZZ3eIBwYWn-UxoFCsbu4UP1PEuYJiG9JmuGHBG08WYTSFX_C-wZntiQ1LriDqFtS3MO)

After execution, a high-level summary report is available for download in .csv format with the following information:

· Executed Scripts;

· Status (Executed, Interrupted or Init failed);

· The number of passed test cases per a script;

· The number of conditionally passed test cases per script;

· The number of failed test cases per a script.

![](https://lh3.googleusercontent.com/s9n8D_Cg67OIdwsUwLKsnGIIcXXFvDrM3njUCC9RGsgcr9gJG5MfHVTPvqg-5Dd22MfVb2jxg4Fq)

You can download the report with the results by pressing Download Report on the left part of the window:

![](https://lh3.googleusercontent.com/ROFMobauZV2-Tn6XUbvFq4ULwR7G0qt1bexVB51RvFMoXYp81BV-wWgAGmaV767Da9Kl6BHpfVty)

The results will be shown in the .csv file as below:

![](https://lh3.googleusercontent.com/JUiNFhZvvzSiJSxC5ZQ-u8G3vRA81m2sxW2k-30O44yEhqmpBLBiEqdNq6waN7UjKOW2f_bahxxX)

