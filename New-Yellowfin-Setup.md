* Click on Administration
* Then select Admin console

### Admin Console

#### Content Folders
* Create `<Project Name> Views`, Folder hierarchy: `Top Level`
  * Add `<Project Name> View Folder`, Folder hierarchy: `<Project Name> Views`
    * Under Advanced settings, check `Default View Folder`
* Create `<Project Name> Reports`, Folder hierarchy: `Top Level`
* Create `<Project Name> Draft Reports`, Folder hierarchy: `<Project Name> Reports`
    * Under Advanced settings, check `Draft Content Default Folder`
* Create `<Project Name> Active Reports`, Folder hierarchy: `<Project Name> Reports`

#### Data Sources
* Add >> Database
* Name: `Project Name`
* Database Type: `PostgreSQL`
* Fill in DB info from server.env
* Click on drop arrow, then Test Connection
* View Type: `Multiple Tables`
* Select `Edit View`

#### Drag and drop view
##### Model
* Drag sys_case to the view & click on gear icon
	* Under Table Options, Click on column and select non multipicklist columns, also exclude:
`investigativeTeamMembers, userBlacklist, systemBlacklist`
* For each multilist, drag in Virtual table
	* Click on SQL
	* Table Name: `case_investigative_team_members`
```sql
-- Get the list of array fields
SELECT table_name, column_name, data_type
FROM information_schema.columns 
WHERE data_type IN ('json', 'ARRAY') 
  AND LEFT(table_name,3)='sys'
  AND column_name NOT IN('computed_search', 'case_email') 
  AND table_name NOT IN('sys_comment', 'sys_customtemplate', 'sys_document', 'sys_emailrule', 'sys_emailtemplate', 'sys_escalation', 'sys_event', 'sys_externalcase', 'sys_filter', 'sys_grid_column', 'sys_grid_filter', 'sys_holiday_entry', 'sys_link_match', 
	                'sys_link_snapshot', 'sys_listitem', 'sys_log', 'sys_notification', 'sys_passwordhistory', 'sys_response', 'sys_searches', 'sys_session', 'sys_translation', 'sys_trigger', 'sys_user', 'sys_workflow', 'sys_workflow_action', 'sys_workflow_state', 'sys_workflow_transition')
ORDER BY table_name, column_name;
```
```sql
	select id, unnest(sys_case.investigative_team_members) as case_investigative_team_members from sys_case
```
* Outer join from sys_case to virtual table id equal id
* Add child doc tables (`Note`, `Party`, `Email`, `Todo`)
* Outer join from sys_case to child tables on id equals case_id
* Check all tables have the properties checked.

##### Prepare
* Click on `+`, `Add Fields`
  * Empty out `Dimension`, `Time`, `Metric` folders
* Click on `+`, Select `Add/Edit Field Folders`
  * Add `Case`, `Party`, `Email`, `Note`, `Todo`
  * Remove `Dimension`, `Time`, `Metric` folders
* Click on `+`, `Add Fields`
  * Drag fields into appropriate folders
* Calculated Fields
  * Add the following the database
```SQL
CREATE FUNCTION getusernamefromid(user_id text)
RETURNS text AS
$BODY$Declare
              user_full_name text;

BEGIN
select sys_user.name into user_full_name  from sys_user where sys_user.id=user_id;
return user_full_name;
END;$BODY$
LANGUAGE plpgsql VOLATILE
COST 100;
ALTER FUNCTION getusernamefromid(text)
OWNER TO postgres;


--Get ID Fields
SELECT
   tc.table_name, 
   kcu.column_name,
   CONCAT('getusernamefromid(',tc.table_name,'.',kcu.column_name,')') as yellowfin_calculation
FROM
   information_schema.table_constraints AS tc
   JOIN information_schema.key_column_usage AS kcu
     ON tc.constraint_name = kcu.constraint_name
   JOIN information_schema.constraint_column_usage AS ccu
     ON ccu.constraint_name = tc.constraint_name
WHERE constraint_type = 'FOREIGN KEY' 
	AND tc.table_name NOT IN('sys_comment', 'sys_customtemplate', 'sys_document', 'sys_emailrule', 'sys_emailtemplate', 'sys_escalation', 'sys_event', 'sys_externalcase', 'sys_filter', 'sys_grid_column', 'sys_grid_filter', 'sys_holiday_entry', 'sys_link_match', 
	'sys_link_snapshot', 'sys_listitem', 'sys_log', 'sys_notification', 'sys_passwordhistory', 'sys_response', 'sys_searches', 'sys_session', 'sys_translation', 'sys_trigger', 'sys_user', 'sys_workflow', 'sys_workflow_action',
	'sys_workflow_state', 'sys_workflow_transition')
	AND kcu.column_name NOT IN ('case_id','parent_id','deleted_by')
ORDER BY tc.table_name, kcu.column_name;

```
* Click on `+`, Add Calclated fields
	* Calculated Fields > Freehand SQL > Dimension
	* Under Formumla, paste `getusernamefromid(sys_case.owner)` and validate sql

### Roles
* Add `<Project Name> System Administrator`, `<Project Name> Case Manager`, `<Project Name> Analyst`, `<Project Name> Read-Only`
* Follow Images

[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/General.png|alt=General]]
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Dashboard.png|alt=General]]
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Report-Builder.png|alt=General]]
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Report-Menu.png|alt=General]]
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Administration.png|alt=General]]


### Users
* Add User
* Inspect the User Role dropdown
* Right click Copy > Copy Outer html
* Edit `options.yellowfin` push and rebuild project

### Adding Access Filters

* Go to Data Sources
  * Under Access Filter
    * Click on `Configure Reference Types`
    * Add new reference Type `CASEID`
  * Click on Add >> SQL Query
    * Name: `CASEID`
    * Data Source: `Project Name`
    * New User Auto Refresh: `true`
    * Paste in query
    * Refresh Type: `overwrite`
    * Refresh Schedule: 10 Minutes
* Go to the View
  * Edit View (Not Clone), Check id column on sys_case
  * On Prepare, drag id field into the Case Folder
    * On the id field just added, click the hamburger menu (three dots)
    * Select Edit format >> Click on Access
    * On the Access Filter, select `CASEID`
    * Close the menu
    * Publish
 


```SQL
SELECT 'USERID', sys_user.yellowfin_username, 'CASEID', sys_case.id
FROM sys_case INNER JOIN sys_user ON
(
    (    
        NOT(sys_user.id = ANY(sys_case.user_blacklist)) OR
        --user_blacklist = '' OR
        user_blacklist IS NULL
    )
    AND
       (
        (
            sys_user.id = ANY(sys_case.investigative_team_members)
        )
        OR
                  (
            (
                (
                    sys_user.employment = 'system_administrator' OR
                    sys_user.employment = 'read_only' OR
                    sys_user.employment = 'case_manager' OR
                    (sys_case.owner = sys_user.id)
                )
                
            )
            OR
            (
                sys_user.employment = 'analyst' AND
                (
                    sys_case.case_matter = ANY(sys_user.case_matter)
                    
                )
            )
            
        )
    )
)
WHERE sys_user.yellowfin_username IS NOT NULL

-- YF SOURCE FILTER
CREATE OR REPLACE VIEW yf_source_filter AS SELECT sys_case.id, sys_user.yellowfin_username FROM sys_case INNER JOIN sys_user ON
(
NOT(sys_user.id = ANY(sys_case.user_blacklist)) OR user_blacklist = '{}' or ARRAY_LENGTH(user_blacklist,1) = 0 OR user_blacklist IS NULL AND
(
((sys_case.owner = sys_user.id) OR (sys_user.id = ANY(sys_case.investigative_team_members)))
OR
(sys_user.employment = 'System Administrator')
OR
((sys_user.employment = 'Case Admin/RSM')
AND ((sys_case.case_type = ANY(sys_user.accessible_case_types)))
AND ((sys_case.privileged_and_confidential = 'false') OR (sys_case.privileged_and_confidential IS NULL))) OR
((sys_user.employment = 'Risk Manager')
AND ((sys_case.case_type = ANY(sys_user.accessible_case_types)))
AND ((sys_case.group = ANY(sys_user.accessible_groups)))
AND ((sys_case.privileged_and_confidential = 'false') OR (sys_case.privileged_and_confidential IS NULL)))
OR
((sys_user.employment = 'Regional Risk Manager')
AND ((sys_case.case_type = ANY(sys_user.accessible_case_types)))
AND ((sys_case.group = ANY(sys_user.accessible_groups)))
AND ((sys_case.region = ANY(sys_user.accessible_regions)))
AND ((sys_case.privileged_and_confidential = 'false') OR (sys_case.privileged_and_confidential IS NULL)))
) )
WHERE sys_user.yellowfin_username IS NOT NULL
```


