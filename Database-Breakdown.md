## Database Breakdown

### DB
```sql
DROP TABLE core_schemaversion CASCADE;
DROP TABLE isight_entity CASCADE;
DROP TABLE isight_field CASCADE;
DROP TABLE schemaversion CASCADE;
DROP TABLE sys_attachment CASCADE;
DROP TABLE sys_case CASCADE;
DROP TABLE sys_case_link CASCADE;
DROP TABLE sys_comment CASCADE;
DROP TABLE sys_document CASCADE;
DROP TABLE sys_email CASCADE;
DROP TABLE sys_emailrule CASCADE;
DROP TABLE sys_emailtemplate CASCADE;
DROP TABLE sys_escalation CASCADE;
DROP TABLE sys_event CASCADE;
DROP TABLE sys_filter CASCADE;
DROP TABLE sys_grid_column CASCADE;
DROP TABLE sys_grid_filter CASCADE;
DROP TABLE sys_holiday_entry CASCADE;
DROP TABLE sys_listitem CASCADE;
DROP TABLE sys_log CASCADE;
DROP TABLE sys_note CASCADE;
DROP TABLE sys_notification CASCADE;
DROP TABLE sys_party CASCADE;
DROP TABLE sys_passwordhistory CASCADE;
DROP TABLE sys_response CASCADE;
DROP TABLE sys_searches CASCADE;
DROP TABLE sys_session CASCADE;
DROP TABLE sys_template CASCADE;
DROP TABLE sys_todo CASCADE;
DROP TABLE sys_translation CASCADE;
DROP TABLE sys_trigger CASCADE;
DROP TABLE sys_user CASCADE;
DROP TABLE sys_workflow CASCADE;
DROP TABLE sys_workflow_action CASCADE;
DROP TABLE sys_workflow_state CASCADE;
DROP TABLE sys_workflow_transition CASCADE;

-- v4.x
DROP TABLE sys_link CASCADE;
DROP TABLE sys_link_match CASCADE;
DROP TABLE sys_link_snapshot CASCADE;
DROP TABLE sys_person CASCADE;
```

### Audit DB
```sql
DROP TABLE audit_log CASCADE;
DROP TABLE core_schemaversion CASCADE;
```
### Quartz DB
```sql
DROP TABLE core_schemaversion CASCADE;
DROP TABLE qrtz_blob_triggers CASCADE;
DROP TABLE qrtz_calendars CASCADE;
DROP TABLE qrtz_cron_triggers CASCADE;
DROP TABLE qrtz_fired_triggers CASCADE;
DROP TABLE qrtz_job_details CASCADE;
DROP TABLE qrtz_locks CASCADE;
DROP TABLE qrtz_paused_trigger_grps CASCADE;
DROP TABLE qrtz_scheduler_state CASCADE;
DROP TABLE qrtz_simple_triggers CASCADE;
DROP TABLE qrtz_simprop_triggers CASCADE;
DROP TABLE qrtz_triggers CASCADE;
```
### Filestore
```sql
DROP TABLE core_schemaversion CASCADE;
DROP TABLE file_uploads CASCADE;
```

#### Breakdown Indicies
```bash
./container-run.sh make breakdown DISABLE_DB_DELETE=true NODE_ENV=development DISABLE_ES_SNAPSHOT=true
```