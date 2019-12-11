# WIP. refer to the setup guide from the yf team.

### Admin Configuration 
- Select _Administration > Configuration_ from the hamburger menu
- Edit the highlighted values to match image
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Configuration.png|alt=Configuration]]
- Under _Language Settings_, check _Multi-language deployment_ and add English
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Language-Configuration.png|alt=Configuration]]

### Administration Console
Select _Admin Console_ from the hamburger menu

#### Content Folders
* Create `<Project Name> Reporting`
  * Folder hierarchy: `Top Level`
* Create `Active Reports`
  * Folder hierarchy: `<Project Name> Reporting`
* Create `Draft Reports`
  * Folder hierarchy: `<Project Name> Reporting`
  * Under Advanced settings, check `Draft Content Default Folder`
* Create `Views`
  * Folder hierarchy: `<Project Name> Reporting`
  * Under Advanced settings, check `Default View Folder`

#### Data Sources
* Add >> Database
* Name: `Project Name`
* Database Type: `PostgreSQL`
* Fill in DB info from server.env
* Click on drop arrow, then Test Connection
* If successful, select Create Views
* View Type: `Multiple Tables`
* Select `Edit View`

#### Drag and drop view
##### Get username function
  * Add the following function the database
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
```
##### Model
* Drag sys_case to the view & click on the gear icon
* Under Table Options, click on column and select the columns to report on
* Get the list of arrays & multi-lists from the database. These are the columns to create virtual tables for
```sql
-- Lists all the multi values, with the table_name
SELECT table_name, column_name, data_type
FROM information_schema.columns 
WHERE data_type IN ('json', 'ARRAY') 
  AND LEFT(table_name,3)='sys'
  AND column_name NOT IN('computed_search', 'case_email') 
  AND table_name NOT IN('sys_comment', 'sys_customtemplate', 'sys_document', 'sys_emailrule', 'sys_emailtemplate', 'sys_escalation', 'sys_event', 'sys_externalcase', 'sys_filter', 'sys_grid_column', 'sys_grid_filter', 'sys_holiday_entry', 'sys_link_match', 
	                'sys_link_snapshot', 'sys_listitem', 'sys_log', 'sys_notification', 'sys_passwordhistory', 'sys_response', 'sys_searches', 'sys_session', 'sys_translation', 'sys_trigger', 'sys_user', 'sys_workflow', 'sys_workflow_action', 'sys_workflow_state', 'sys_workflow_transition')
ORDER BY table_name, column_name;
```
* For each multilist, drag in Virtual table
  * Sample SQL, replace the column with right name
```sql
select id, context_yellowfin_username, getusernamefromid(unnest(vw_sys_case.investigative_team_members)) as investigative_team_members from vw_sys_case
```
* Outer join from sys_case to virtual table id equal id
* Add child doc tables (`Note`, `Party`, `Todo`)
* Outer join from sys_case to child tables on id equals case_id
* Check all tables have the properties checked.
* Conditions
  * Case:
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Case-Conditions.png|alt=Case-Condition]]
  * Child Docs:
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Child-Conditions.png|alt=Case-Condition]]
* Go to the next tab, `Prepare`

##### Prepare
* Click on `+`, Select `Add/Edit Field Folders`
  * Add `Case`, `Party`, `Note`, `Todo`
* Click on `+`, `Add Fields`
  * Drag fields into appropriate folders
* Calculated Fields
  * Display the list of the id fields
```sql
-- Displays the list of id fields and the calculation value
SELECT
CONCAT('vw_',table_name) as table_name,
column_name,
CONCAT('getusernamefromid(','vw_',table_name,'.',column_name,') as ',column_name) as yellowfin_field
FROM information_schema.columns
WHERE
data_type IN ('character varying')
AND character_maximum_length = '36' AND LEFT(table_name,3)='sys'
AND table_name NOT IN
('sys_assignment_rule', 'sys_comment', 'sys_dialing_instruction', 'sys_document', 'sys_emailrule', 'sys_employee', 'sys_escalation', 'sys_event', 'sys_grid_column', 'sys_grid_filter',
'sys_holiday_entry', 'sys_link_match', 'sys_link_snapshot', 'sys_link', 'sys_list', 'sys_listitem', 'sys_log', 'sys_message', 'sys_notification', 'sys_passwordhistory',
'sys_permission', 'sys_person', 'sys_response', 'sys_role_filter', 'sys_role_permission', 'sys_searches', 'sys_session', 'sys_template', 'sys_todo_automation',
'sys_translation', 'sys_trigger', 'sys_user_role', 'sys_user_specific_permission', 'sys_workflow', 'sys_workflow_action', 'sys_workflow_state', 'sys_workflow_transition')
AND column_name NOT IN
('case_id', 'case_1_id', 'case_2_id', 'created_by_session', 'deleted_by', 'email_thread_id', 'id', 'latest_snapshot_id',
'parent', 'parent_id') ORDER BY
table_name, column_name;

```

```sql
-- ID Fields
-- TABLE NAME: VW_SYS_CASE_IDS
SELECT
id,
context_yellowfin_username, getusernamefromid(vw_sys_case.assigned_by) as assigned_by, getusernamefromid(vw_sys_case.created_by) as created_by, getusernamefromid(vw_sys_case.last_updated_by) as last_updated_by, getusernamefromid(vw_sys_case.owner) as owner
FROM vw_sys_case
```
```sql
-- Sample ID Field for child docs
SELECT
id,
context_yellowfin_username, 
getusernamefromid(vw_sys_associatedloan.created_by) as created_by, getusernamefromid(vw_sys_associatedloan.last_updated_by) as last_updated_by
FROM vw_sys_associatedloan
```
* Click on `+`, Add Calclated fields
  * Fill out the pop window
    * Calculated Field Name: name of the field, e.g. `owner`
    * Field Folder: the entity to go in, e.g. `case`
    * Formula Type: `Freehand SQL`
    * In the texteditor, paste the SQL statement, e.g. `getusernamefromid(sys_case.owner)` 
    * Validate sql, then save
* Go to the `Publish` tab
  * Use `<Project Name> MasterView`
  * Hit `Save & Publish`

### Roles
* Click on Add, use the following images to create one user, then copy that user into the other roles
  * `<Project Name> System Administrator`, `<Project Name> Case Manager`, `<Project Name> Analyst`, `<Project Name> Read-Only`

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

### Data Sources (Access Filters)
* Edit the create statement below to match your acl, and paste it in your database.
```sql
--- Create statement for YF_SOURCE_FILTER view (Goes in the database)
CREATE OR REPLACE VIEW yf_source_filter AS
SELECT sys_case.id, sys_user.yellowfin_username
FROM sys_case INNER JOIN sys_user ON
(
    (
        (
            NOT(sys_user.id = ANY (sys_case.user_blacklist)) OR sys_case.user_blacklist IS NULL
        )
        AND
        (
            NOT(sys_user.id = ANY (sys_case.system_blacklist)) OR sys_case.system_blacklist IS NULL
        )
    )
    AND
    (
        sys_case.confidential != true OR
        sys_user.view_confidential = true
    )
    AND
    (
        (
            (sys_case.owner = sys_user.id) OR
            (sys_user.id = ANY(sys_case.investigative_team_members))
        )
        OR
        (
            sys_user.employment = 'system_administrator' OR
            sys_user.employment = 'read_only' OR
            sys_user.employment = 'case_manager'
        )
        OR
        (
            sys_user.employment = 'analyst' AND
            (
                sys_case.department = ANY(sys_user.department)
            )
        )
    )
)
WHERE
(
    sys_user.yellowfin_username != ''
        OR
    sys_user.yellowfin_username IS NOT NULL
);
```
* Under Data Sources, select your data source
  * Under Access Filter
    * Click on `Configure Reference Types`
    * Add new reference Type `CASEID`
  * Click on Add >> SQL Query
    * Name: `CASEID`
    * Data Source: `Project Name`
    * New User Auto Refresh: `false`
    * Paste in query below
    * Refresh Type: `overwrite`
    * Refresh Schedule: 10 Minutes
```sql
--- YF Source Filter Query (Goes in YF)
SELECT 'USERID', yellowfin_username, 'CASEID', yellowfin_username FROM sys_user
WHERE yellowfin_username != '' OR yellowfin_username IS NOT NULL
```
* Go to the View & Edit
  * The _YF_SOURCE_FILTER_ table should now be visible on the left side
  * Drag over into the Entity Relationship Diagram
  * Create an inner join from `yf_source_filter` to `sys_case`, where id equals id
  * Check the yellowfin_username column on `yf_source_filter`
  * On the _Prepare_ tab, drag `yellowfin_username`field into the Case folder, from `yf_source_filter`
    * Hover over the `yellowfin_username` field just added, and click the hamburger menu (three dots)
    * Select Edit format >> Click on Access
    * On the Access Filter, select `CASEID` & Close the popup window
    * Select the Lock icon up top, Access Filter >> Check `CASEID` as a default filter
    * Close the popup
    * Publish > Save and Publish
 


```SQL
--- OLD ACL Source Filter (Skip if followed steps above)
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
```

### Importing translations
- Download the translation file from `Administration` >> `Content Translation`
  - Select Begin
  - Select English
  - Select Export All
  - Click on `Export`
- Create the file below in your config
- Run the script and specify the path to the file
  - `node path/to/js/file.js path/to/translation/file.csv`

```js
var _ = require('lodash');
var fs = require('fs');
var reader = require('buffered-reader');
var knex = require('isight/services/db.js');

var outputData = [];
var missingData = [];

if (process.argv.length < 3) {
	console.log('ex. node script/translate-yf.js <input_file> <language>');
	process.exit(0);
}

var input = process.argv[2];
var locale = process.argv[3] || 'en_US';

knex('sys_translation')
	.select('value', 'key')
	.where('locale', locale)
	.then(function(translations) {
		new reader.DataReader(input, { encoding: 'utf8' }).
			on('error', function(error) {
				console.log(error);
		}).
		on('line', function(row) {
			var rowData = row.split(',');
			var field = rowData.length >= 4 ? rowData[3] : null;
			var isValid = rowData && rowData[1] === 'VIEWFIELDNAME' &&
				field && field.indexOf(' ') === -1 && !/[A-Z]/.test(field[0]);
			if (isValid) {
				var translation = _.result(_.findWhere(translations, { 'key': _.camelCase(field).toLowerCase() }), 'value');
			if (translation) {
				if (rowData.length >= 5) {
					rowData[4] = translation;
				} else {
					rowData.push(translation);
				}
			} else {
				missingData.push(field);
			}
		}
		outputData.push(rowData);
	}).
	on('end', function() {
		var stream = fs.createWriteStream(input);
		stream.once('open', function() {
			_.each(outputData, function(line) {
				stream.write(line.join() + '\n');
			});
			stream.end();
		});
		console.log(' >>', input, 'updated.');
		console.log('No translations were found for the following fields:\n', missingData.join(', '));
		process.exit(0);
	}).
	read();
});
```