## Admin Configuration
- Select _Administration > Configuration_ from the hamburger menu
- Edit the highlighted values to match image
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Configuration.png|alt=Configuration]]
- Under _Language Settings_, check _Multi-language deployment_ and add English
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Language-Configuration.png|alt=Configuration]]

## Administration Console
Select _Admin Console_ from the hamburger menu

### Content Folders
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

### Data Sources
* Add >> Database
* Name: `Project Name`
* Database Type: `PostgreSQL`
* Fill in DB info from server.env
* Click on drop arrow, then Test Connection
* If successful, select `Create Views`
* View Type: `Multiple Tables`
* Select `Edit View`


### Views
##### Creating Joins
In v5 we use the views not table, so in place of `sys_case` we use `vw_sys_case` instead
* Drag `vw_sys_case`, `vw_sys_party`, `vw_sys_todo`, `vw_sys_note` and custom child docs to the view
* Click on the new join button on `vw_sys_case` to join from the case to each child doc
* Add the two joins as seen in the image below, on:
  * `vw_sys_case.id`=`vw_sys_childdoc.caseid`
  * `vw_sys_case.context_yellowfin_username`=`vw_sys_childdoc.context_yellowfin_username`
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/SYS_CASE-TO-SYS_CHILD_DOC.png|alt=SYS_CASE-TO-SYS_CHILD_DOC]]

##### Adding Conditions
For each table, a condition will need to be put on it to remove DRAFT, canceled or deleted records
* To add a condition to a table, click on the Gear icon
* Under `Table Options`, click on `Conditions` and then the `Add` button
* For `vw_sys_case` we remove draft and canceled cases
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Case-Conditions.png|alt=Case-Condition]]
* For each child doc we remove deleted records
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/Child-Conditions.png|alt=Case-Condition]]

##### Selecting Reportable fields
For each virtual table in the view we select the fields that we want to make reportable
* Under `Table Options`, click on `Columns` and check the columns to report on
* Create the `getusernamefromid` function in the i-Sight database

###### getusernamefromid function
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
* Uncheck the multi-value fields
  * Run the following script in the i-Sight database to get the list of array/json fields

###### array fields function
```sql
SELECT
CONCAT('vw_',table_name) as table_name, column_name,
data_type
FROM information_schema.columns
WHERE
data_type IN ('ARRAY')
AND LEFT(table_name,3)='sys' AND table_name NOT IN
('sys_assignment_rule', 'sys_dialing_instruction', 'sys_document', 'sys_emailrule', 'sys_escalation', 'sys_event', 'sys_grid_column', 'sys_grid_filter',
'sys_holiday_entry', 'sys_link_match', 'sys_link_snapshot', 'sys_list', 'sys_listitem', 'sys_log', 'sys_message', 'sys_notification', 'sys_passwordhistory',
'sys_permission', 'sys_person', 'sys_response', 'sys_role_filter', 'sys_role_permission', 'sys_searches', 'sys_session', 'sys_template', 'sys_todo_automation',
'sys_translation', 'sys_trigger', 'sys_user_role', 'sys_user_specific_permission', 'sys_workflow', 'sys_workflow_action', 'sys_workflow_state', 'sys_workflow_transition')
AND column_name NOT IN
('case_email', 'computed_search', 'content_searchable','exclude_from_purge',
'investigative_team_members', 'files', 'attachments', 'failed_recipients', 'recipients', 'perm', 'service','sys_active','sys_processing','sys_submitted', 'system_blacklist', 'user_blacklist') ORDER BY
table_name, column_name;
```
  * Uncheck the columns that show up under `column_name` from their respective tables
  * For each entity create a virtual table for the array fields
    * Drag in `Virtaul Table` from the left hand `Database Tables`
    * Click on `SQL`, use `<table_name>_IDS` convention, e.g. `VW_SYS_CASE_IDS`
    * See some `VW_SYS_CASE_ARRAYS` template query below (You do not need the getusernamefromid function for non id fields)
```sql
-- VW_SYS_CASE_ARRAYS
SELECT
id,
context_yellowfin_username,
getusernamefromid(unnest(vw_sys_case.investigative_team_members)) as investigative_team_members
FROM vw_sys_case
```
  * Create a join from the parent to the arrays table, see image below
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/SYS_CASE_ARRAYS.png|alt=SYS_CASE_ARRAYS]]
  * For each `_ARRAYS` table check the columns, excluding `id` & `context_yellowfin_username`

* Uncheck the id fields
* Run the following script in the i-Sight database to get the list of id fields

###### id fields function
```sql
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
  * Uncheck the fields columns that show up under `column_name` from their respective tables
  * For each entity create a virtual table for the id fields
    * Drag in `Virtaul Table` from the left hand `Database Tables`
    * Click on `SQL`, use `<table_name>_IDS` convention, e.g. `VW_SYS_CASE_IDS`
    * See some template queries below, also add in custom entities
```sql
-- VW_SYS_CASE_IDS
SELECT
id,
context_yellowfin_username,
getusernamefromid(vw_sys_case.assigned_by) as assigned_by,
getusernamefromid(vw_sys_case.created_by) as created_by,
getusernamefromid(vw_sys_case.last_updated_by) as last_updated_by,
getusernamefromid(vw_sys_case.owner) as owner
FROM vw_sys_case

-- VW_SYS_NOTE_IDS
SELECT
id,
context_yellowfin_username,
getusernamefromid(vw_sys_note.created_by) as created_by,
getusernamefromid(vw_sys_note.last_updated_by) as last_updated_by
FROM VW_SYS_NOTE

-- VW_SYS_PARTY_IDS
SELECT
id,
context_yellowfin_username,
getusernamefromid(vw_sys_party.created_by) as created_by,
getusernamefromid(vw_sys_party.last_updated_by) as last_updated_by
FROM VW_SYS_PARTY

-- VW_SYS_TODO_IDS
SELECT
id,
context_yellowfin_username,
getusernamefromid(vw_sys_todo.assigned_by) as assigned_by,
getusernamefromid(vw_sys_todo.closed_by) as closed_by,
getusernamefromid(vw_sys_todo.created_by) as created_by,
getusernamefromid(vw_sys_todo.last_updated_by) as last_updated_by,
getusernamefromid(vw_sys_todo.responsible) as responsible
FROM VW_SYS_TODO
```
  * Create a join from the parent to the ids table, see image below
[[https://github.com/CEXNIbe/ReadMe/blob/master/yf-images/SYS_CASE_IDS_JOIN.png|alt=SYS_CASE_IDS_JOIN]]
  * For each `_IDS` table check the columns, excluding id & context_yellowfin_username

##### Prepare
Click on the select the `Prepare` tab from the top navigation bar
* Click on `+`, Select `Add/Edit Field Folders`
  * Add `Case`, `Party`, `Note`, `Todo` and custom child docs
* Click on `+`, `Add Fields`
  * Drag fields into appropriate folders in alphabetical order
* Go to the `Publish` tab
  * Use `<Project Name> MasterView`
  * Hit `Save & Publish`


### Access Filter
Go back to `Administration Console`, expand `Data Sources` and select your database
* Expand the `Access Filters` section and select `Configure Reference Types`
* In the popup window, add `CASEID` in the textbox and click on `Add`
* Now select `Add` >> `Continue` >> `SQL Query` >> `Continue`
* Fill in the form
  * Name: `CASEID`
  * Data Source: choose your db
  * New User Auto Refresh: on
```sql
--- SQL QUERY
SELECT 'USERID', yellowfin_username, 'CASEID', yellowfin_username FROM sys_user
WHERE yellowfin_username != '' OR yellowfin_username IS NOT NULL
```
* Validate the query and complete the form
  * Refresh Type: `Overwrite`
  * Refresh Schedule: on >> 5 Minutes
  *  New User Auto Refresh: on

* Click on `Submit` then `Done`

##### Apply the source filter
* Go to views, `Browse` >> `Views` and select the view to apply the filter to
* In the popup window select`Edit View` >> check `Edit` radio >> then click on `Edit`
* Check the `context_yellowfin_username` column under `VW_SYS_CASE`
* Go the `Prepare` tab, and drag the `context_yellowfin_username` field into the `case` folder
    * Hover over the `context_yellowfin_username` field just added, and click the hamburger menu (three dots)
    * Select `Edit format` >> click on `Access`
    * On the `Access Filter`, select `CASEID` & Close the popup window
    * Select the Lock icon up top, `Access Filter` >> Check `CASEID` as a default filter
    * Close the popup
    * Publish > Save and Publish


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
/* eslint-disable no-console */
const _ = require('lodash');
const fs = require('fs');
const reader = require('buffered-reader');
const knex = require('isight/services/db.js');

const outputData = [];
const missingData = [];
if (process.argv.length < 3) {
	console.log('ex. node script/translate-yf.js <input_file> <language>');
	process.exit(0);
}
const input = process.argv[2];
const locale = process.argv[3] || 'en_US';
knex('sys_translation')
	.select('value', 'key')
	.where('locale', locale)
	.then((translations) => {
		new reader.DataReader(input, { encoding: 'utf8' })
			.on('error', (error) => {
				console.log(error);
			})
			.on('line', (row) => {
				const rowData = row.split(',');
				const field = rowData.length >= 4 ? rowData[3] : null;
				const isValid = rowData && rowData[1] === 'VIEWFIELDNAME'
				&& field && field.indexOf(' ') === -1 && !/[A-Z]/.test(field[0]);
				if (isValid) {
					const translation = _.result(_.find(translations, t => t.key === _.camelCase(field).toLowerCase()), 'value');
					if (translation) {
						if (rowData.length >= 5) {
							rowData[4] = `"${translation}"`;
						} else {
							rowData.push(`"${translation}"`);
						}
					} else {
						missingData.push(field);
					}
				}
				outputData.push(rowData);
			})
			.on('end', () => {
				const stream = fs.createWriteStream(input);
				stream.once('open', () => {
					_.each(outputData, (line) => {
						stream.write(`${line.join()}\n`);
					});
					stream.end(null, () => process.exit());
				});
				console.log(' >>', input, 'updated.');
				console.log('No translations were found for the following fields:\n', missingData.join(', '));
			})
			.read();
	});

```