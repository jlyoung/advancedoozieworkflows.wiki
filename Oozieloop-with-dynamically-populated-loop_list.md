I've created a new Oozie workflow application which again uses [Jeremy Beard's oozieloop](https://github.com/jeremybeard/oozieloop) project.
However this demo does not use a hard-coded loop_list in the job.properties file.
Instead I use a shell script and Oozie shell action to read a randomly selected row from a CSV file.
That comma separated row of data dynamically populates the loop_list variable.
The loop_list is iterated over by the oozieloop project's loop.xml file.
For each element in the loop_list, a separate sub-workflow is called and a new file with that element's value as the filename is created in HDFS.
In my demo, I do not modify Jeremy Beard's oozieloop xml files other than replacing occurrences of */your/path/to/* with *${wfDir}*.

Getting a fresh copy of the [oozieloop](https://github.com/jeremybeard/oozieloop) project:

```
[oozie@jyoung-hdp234-1 ooziedemo]$ mkdir -p dynamiclistloop
[oozie@jyoung-hdp234-1 ooziedemo]$ cd dynamiclistloop
[oozie@jyoung-hdp234-1 dynamiclistloop]$ git clone https://github.com/jeremybeard/oozieloop.git
```

Replacing occurrences of `/your/path/to/` with `${wfDir}`

```
[oozie@jyoung-hdp234-1 dynamiclistloop]$ cp oozieloop/*.xml ./
[oozie@jyoung-hdp234-1 dynamiclistloop]$ mv oozieloop/ ../
[oozie@jyoung-hdp234-1 dynamiclistloop]$ find ./ -name "*.xml" -type f  -exec sed -i -e 's|/your/path/to/|\${wfDir}/|g' {} \;
```

`data.csv` - Where we will be getting our randomly selected loop_list values

```
row1col1,row1col2,row1col3,row1col4
row2col1,row2col2,row2col3,row2col4
row3col1,row3col2,row3col3,row3col4
row4col1,row4col2,row4col3,row4col4
row5col1,row5col2,row5col3,row5col4
row6col1,row6col2,row6col3,row6col4
row7col1,row7col2,row7col3,row7col4
row8col1,row8col2,row8col3,row8col4
row9col1,row9col2,row9col3,row9col4
row10col1,row10col2,row10col3,row10col4
```

`select_random_row_list.sh` - The shell script that will randomly select a row from data.csv and output it as *loop_list=&lt;row contents&gt;*

```
#!/usr/bin/env bash
csv_file=$1
if [[ -n "$csv_file" ]]; then
    line_count=$(wc -l "$csv_file")
    random_number=$((($RANDOM % 10) + 1))
    loop_list=$(awk 'NR == n' n=$random_number "$csv_file")
    echo "loop_list=$loop_list"
else
    echo "argument error"
    exit 1
fi
```

`job.properties` - Configuration settings for my Oozie workflow. Modify these values to appropriate values for your cluster.

```
nameNode=hdfs://jyoung-hdp234-1.openstacklocal:8020
jobTracker=jyoung-hdp234-2.openstacklocal:8050
wfDir=${nameNode}/user/${user.name}/ooziedemo/dynamiclistloop
oozie.wf.application.path=${wfDir}/workflow.xml
loopWorkflowPath=${wfDir}/touch_list_fields.xml
loop_parallel=false
loop_type=list
```

`workflow.xml` - The entry point for this demo. 
Calls select_random_row_list.sh to dynamically generate a loop_list variable to loop over. 
Calls a sub-workflow to create files with the list value as the filename in an output folder in HDFS.

```
<workflow-app name="dynamiclistloop" xmlns="uri:oozie:workflow:0.4">
    <global>
        <job-tracker>${jobTracker}</job-tracker>
        <name-node>${nameNode}</name-node>
    </global>

    <start to="generate_list"/>

<!-- Execute a shell script that will output one randomly selected row from a CSV (data.csv) file as:
         loop_list=comma,separated,fields,from,csv,row
     The purpose of this is to generate a dynamically populated loop_list and store it in a variable 
     as opposed to a hard-coded loop_list configured in the job.properties file.
     Capture the output for use in the "loop" action.
-->
    <action name ="generate_list">
        <shell xmlns="uri:oozie:shell-action:0.1">
            <job-tracker>${jobTracker}</job-tracker>
            <name-node>${nameNode}</name-node>
            <exec>select_random_row_list.sh</exec>
            <argument>data.csv</argument>
            <file>select_random_row_list.sh#select_random_row_list.sh</file>
            <file>data.csv#data.csv</file>
            <capture-output/>
        </shell>
        <ok to="loop"/>
        <error to="generate_list_error"/>
    </action>

<!-- For each element in loop_list, execute the sub-workflow referenced at ${loopWorkflowPath}
     (in this case, touch_list_fields.xml - which will create a new file in HDFS with the loop
     element as the filename).
--> 
    <action name="loop">
        <sub-workflow>
            <app-path>${wfDir}/loop.xml</app-path>
            <propagate-configuration/>
            <configuration>
<!-- In Jeremy Beard's original oozieloop project, the value of loop_list is hard-coded in
     the jobs.properties file. In this demo, loop_list is a dynamically populated variable.
     The values for loop_list are randomly chosen from a CSV file in the "generate_list"
     action above and stored as a "property" with the following block.
-->
                <property>
                    <name>loop_list</name>
                    <value>${wf:actionData('generate_list')['loop_list']}</value>
                </property>
<!-- The following block defines the path to the sub-workflow -->
                <property>
                    <name>loop_action</name>
                    <value>${loopWorkflowPath}</value>
                </property>
                <property>
                    <name>loop_name</name>
                    <value>dynamic_list_loop</value>
                </property>
<!-- The following block creates a timestamp variable used to generate a uniqe folder
     name to store the output files each time this Oozie workflow is run.
     It converts ISO 8601 timestamp format to yyyyMMddHHmm.
-->
                <property>
                    <name>folder_timestamp</name>
                    <value>${replaceAll(timestamp(),"^(\\d{4})-(\\d{2})-(\\d{2})T(\\d{2})\\:(\\d{2}).*$","$1$2$3$4$5")}</value>
                </property>
            </configuration>
        </sub-workflow>
        <ok to="end"/>
        <error to="loop_error"/>
    </action>

    <kill name="generate_list_error">
        <message>An error occurred whle executing the generate_list shell action! Action failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
    </kill>

    <kill name="loop_error">
        <message>An error occurred whle executing the loop / dynamic_list_loop sub-workflow! Action failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
    </kill>

    <end name="end"/>
</workflow-app>
```

`touch_list_fields.xml` - The sub-workflow which does the actual work of creating an HDFS file with the name of the list value.

```
<workflow-app name="touch_file_${loop_value}" xmlns="uri:oozie:workflow:0.4">
<!-- This sub-workflow is the logic called by the loop that does the actual work. -->
    <global>
        <job-tracker>${jobTracker}</job-tracker>
        <name-node>${nameNode}</name-node>
    </global>

    <start to="prepare_folder"/>

<!-- Ensure the /user/oozie/ooziedemo/dynamiclistloop/output/yyyyMMddHHmm
     folder exists.
-->
    <action name="prepare_folder">
        <fs>
            <mkdir path="${wfDir}/output/${folder_timestamp}"/>
        </fs>
        <ok to="touch_file_name_from_list" />
        <error to="fail"/>
    </action>

<!-- Using the loop_value variable passed in from the parent workflow,
     create a file in HDFS whose name consists of the loop_value follwed
     by ".txt"
-->
    <action name="touch_file_name_from_list">
        <fs>
            <touchz path="${wfDir}/output/${folder_timestamp}/${loop_value}.txt"/>
        </fs>
        <ok to="end" />
        <error to="fail"/>
    </action>

    <kill name="fail">
        <message>Script failed, error message[${wf:errorMessage(wf:lastErrorNode())}]</message>
    </kill>
    <end name='end' />
</workflow-app>
```

Copying workflow application and supporting files to HDFS:

```
[oozie@jyoung-hdp234-1 dynamiclistloop]$ cd ../
[oozie@jyoung-hdp234-1 ooziedemo]$ hdfs dfs -copyFromLocal dynamiclistloop /user/oozie/ooziedemo/
```

HDFS before executing the workflow:

```
[oozie@jyoung-hdp234-1 ooziedemo]$ hdfs dfs -ls /user/oozie/ooziedemo/dynamiclistloop
Found 8 items
-rw-r--r--   3 oozie hdfs        364 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/data.csv
-rw-r--r--   3 oozie hdfs        292 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/job.properties
-rw-r--r--   3 oozie hdfs       1839 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/loop.xml
-rw-r--r--   3 oozie hdfs       4853 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/loop_list_step.xml
-rw-r--r--   3 oozie hdfs       3912 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/loop_range_step.xml
-rw-r--r--   3 oozie hdfs        277 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/select_random_row_list.sh
-rw-r--r--   3 oozie hdfs       1185 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/touch_list_fields.xml
-rw-r--r--   3 oozie hdfs       3483 2017-01-14 15:52 /user/oozie/ooziedemo/dynamiclistloop/workflow.xml
```

Executing the workflow:

```
[oozie@jyoung-hdp234-1 ooziedemo]$ cd dynamiclistloop
[oozie@jyoung-hdp234-1 dynamiclistloop]$ export OOZIE_URL=http://jyoung-hdp234-1.openstacklocal:11000/oozie
[oozie@jyoung-hdp234-1 dynamiclistloop]$ oozie job -run -config job.properties -verbose -debug
```

Monitoring job progress:

```
[oozie@jyoung-hdp234-1 dynamiclistloop]$ oozie job -info 0000166-161213015814745-oozie-oozi-W -verbose
Job ID : 0000166-161213015814745-oozie-oozi-W
------------------------------------------------------------------------------------------------------------------------------------
Workflow Name : dynamiclistloop
App Path      : hdfs://jyoung-hdp234-1.openstacklocal:8020/user/oozie/ooziedemo/dynamiclistloop/workflow.xml
Status        : SUCCEEDED
Run           : 0
User          : oozie
Group         : -
Created       : 2017-01-14 16:43:51 GMT
Started       : 2017-01-14 16:43:51 GMT
Last Modified : 2017-01-14 16:44:21 GMT
Ended         : 2017-01-14 16:44:21 GMT
CoordAction ID: -

Actions
------------------------------------------------------------------------------------------------------------------------------------
ID	Console URL	Error Code	Error Message	External ID	External Status	Name	Retries	Tracker URI	Type	Started	Status	Ended
------------------------------------------------------------------------------------------------------------------------------------
0000166-161213015814745-oozie-oozi-W@:start:	-	-	-	-	OK	:start:	0	-	:START:	2017-01-14 16:43:51 GMT	OK	2017-01-14 16:43:51 GMT
------------------------------------------------------------------------------------------------------------------------------------
0000166-161213015814745-oozie-oozi-W@generate_list	http://jyoung-hdp234-2.openstacklocal:8088/proxy/application_1484268183747_0012/	-	-	job_1484268183747_0012	SUCCEEDED	generate_list	0	jyoung-hdp234-2.openstacklocal:8050	shell	2017-01-14 16:43:51 GMT	OK	2017-01-14 16:44:13 GMT
------------------------------------------------------------------------------------------------------------------------------------
0000166-161213015814745-oozie-oozi-W@loop	http://jyoung-hdp234-1.openstacklocal:11000/oozie?job=0000167-161213015814745-oozie-oozi-W	-	-	0000167-161213015814745-oozie-oozi-W	SUCCEEDED	loop	0	local	sub-workflow	2017-01-14 16:44:13 GMT	OK	2017-01-14 16:44:20 GMT
------------------------------------------------------------------------------------------------------------------------------------
0000166-161213015814745-oozie-oozi-W@end	-	-	-	-	OK	end	0	-	:END:	2017-01-14 16:44:21 GMT	OK	2017-01-14 16:44:21 GMT
------------------------------------------------------------------------------------------------------------------------------------
```

HDFS after executing the workflow:

```
[oozie@jyoung-hdp234-1 dynamiclistloop]$ hdfs dfs -ls /user/oozie/ooziedemo/dynamiclistloop/output
Found 1 items
drwxr-xr-x   - oozie hdfs          0 2017-01-14 16:44 /user/oozie/ooziedemo/dynamiclistloop/output/201701141644
[oozie@jyoung-hdp234-1 dynamiclistloop]$ hdfs dfs -ls /user/oozie/ooziedemo/dynamiclistloop/output/201701141644
Found 4 items
-rw-r--r--   3 oozie hdfs          0 2017-01-14 16:44 /user/oozie/ooziedemo/dynamiclistloop/output/201701141644/row3col1.txt
-rw-r--r--   3 oozie hdfs          0 2017-01-14 16:44 /user/oozie/ooziedemo/dynamiclistloop/output/201701141644/row3col2.txt
-rw-r--r--   3 oozie hdfs          0 2017-01-14 16:44 /user/oozie/ooziedemo/dynamiclistloop/output/201701141644/row3col3.txt
-rw-r--r--   3 oozie hdfs          0 2017-01-14 16:44 /user/oozie/ooziedemo/dynamiclistloop/output/201701141644/row3col4.txt
```

End result, the 3rd row was randomly chosen from the data.csv file and that row's values were used to populate loop_list.