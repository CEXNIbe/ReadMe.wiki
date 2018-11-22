#### Query
```sql
SELECT
            value AS "Field Name",
            '{' || SUBSTR(group_name, 5) || '.' || key || '}' AS "Template Value"
FROM
            sys_translation
WHERE
            group_name IN ('sys/case', 'sys/note', 'sys/party', 'sys/todo')
AND
            subgroup_name = 'fields'
ORDER BY
            group_name,
            value;
```

* Output the result to a file, from the psql terminal run:
  * `\o template.txt`, this outputs the result to a file
  * Run the query above to output to a file.

#### Alternatively, you can output the columns one at a time, into different files.
You can output the columns one at a time to make it easier to copy & paste into excel
  * `\o field.txt`
```sql
SELECT
            value AS "Field Name"
FROM
            sys_translation
WHERE
            group_name IN ('sys/case', 'sys/note', 'sys/party', 'sys/todo')
AND
            subgroup_name = 'fields'
ORDER BY
            group_name,
            value;
```
  * `\o template.txt`, change the output file to output template values

```sql
SELECT
            '{' || SUBSTR(group_name, 5) || '.' || key || '}' AS "Template Value"
FROM
            sys_translation
WHERE
            group_name IN ('sys/case', 'sys/note', 'sys/party', 'sys/todo')
AND
            subgroup_name = 'fields'
ORDER BY
            group_name,
            value;
```