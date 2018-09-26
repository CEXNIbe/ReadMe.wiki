* Click on Administration
* Then select Admin console

### Admin Console

#### Content Folder
* Views Folder
  * Add `Project Views`, Folder hierarchy: Top Level
  * Add `Project View Folder`, Folder hierarchy: under `Project Views`
    * Under Advanced settings, select `Default View Folder`
* Create `Project Name Reports` as Main Category
* Create `Project Name Draft Reports` as Sub Category
	* Check Draft Content Storage for drafts
* Create `Project Name Active Reports` as Sub Category
* All reports should be active (Have the check mark)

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
	select id, unnest(sys_case.investigative_team_members) as case_investigative_team_members from sys_case
```
* Outer join from sys_case to virtual table id equal id
* Add child doc tables (`Note`, `Party`, `Email`, `Todo`)
* Outer join from sys_case to child tables on id equals case_id
* Check all tables have the properties checked.

##### Prepare
* Select `+` button from bottom left, Add/Edit Folders
* Click on `+`, `Add Fields`
  * Empty out `Dimension, Time, metric` folders
* Click on `Add Field Folder` from bottom of pop up
  * Add `Case`, `Party`, `Email`, `Note`, `Todo`
  * Remove `Dimension, Time, metric` folders
* Click on `+`, `Add Fields`
  * Drag fields into the right folders (LEft to right)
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
```
* Click on `+`, Add Calclated fields
	* Calculated Fields > Freehand SQL > Dimension
	* Drag Dimension to Entity Folder
	* Name field & set status to active
	* Under Formumla, paste `getusernamefromid(sys_case.owner)` and validate sql

### Roles
* Add `Project Name System Administrator`, `Project Name Case Manager`, `Project Name Analyst`, `Project Name Read-Only`
* Follow Images
	* Dashboard
![alt text](/Users/nibe/git/workspace/notes/res/dashboard.png "Dashboard Screenshot")
	* General
![alt text](/Users/nibe/git/workspace/notes/res/general.png "General Screenshot")
	* Report Builder
![alt text](/Users/nibe/git/workspace/notes/res/report_builder.png "Report Builder Screenshot")
	* Report Menu
![alt text](/Users/nibe/git/workspace/notes/res/report_menu.png "Report Menu Screenshot")

### Users
* Add User
* Inspect the User Role dropdown
* Right click Copy > Copy Outer html
* Edit `options.yellowfin` push and rebuild project

### After Cases have been created

* Go to Data Sources
```SQL
select 'USERID', sys_user.yellowfin_username, sys_case.id from sys_case inner join sys_user on (sys_case.owner = sys_user.id or sys_user.employment = 'System Administrator')

select 'USERID', sys_user.yellowfin_username,  'DEPARTMENT', sys_case.id from sys_case inner join sys_user on ((sys_case.owner = sys_user.id or sys_user.employment = 'System Administrator') or sys_case.department = ANY (sys_user.department))

SELECT 'USERID', sys_user.yellowfin_username, 'CASEID', sys_case.id from sys_case inner join sys_user on (
	sys_user.id = sys_case.owner OR
	sys_user.id = ANY (sys_case.investigative_team_members) OR
	sys_case.department = ANY (sys_user.department) OR
	sys_user.employment = 'System Administrator' OR
	sys_user.employment = 'Case Manager' OR
	sys_user.employment = 'Read Only'
)
```
* Access Filter
![alt text](/Users/nibe/git/workspace/notes/res/access_filter.png "Access Filter Screenshot")