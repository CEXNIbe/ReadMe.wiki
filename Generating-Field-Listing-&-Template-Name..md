## Outputting the field names and template values to different files.
This method makes it easier to copy and paste the results into excel one column at a time.
  * Log into the database
  * From the SQL prompt, redirect the output from the terminal to a `.txt` file
    * `\o field.txt`
  * Output the field names (there should be no output on the terminal, since we changed it to a file earlier)
```sql
# include custom forms in the where condition list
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
  * Now change the output file, so we don't override the previous result
    * `\o template.txt`
 * Output the Template Values for the fields.
```sql
# include custom forms in the where condition list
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
  * Exit the database, the two files we just created `field.txt` & `template.txt`, should be in the current directory.
  * Copy the results from each file into an excel sheet


## Outputting the field names and template values to the same file.
  * Log into the database
  * From the SQL prompt, redirect the output from the terminal to a `.txt` file
    * `\o template.txt`
  * Output the field names
```sql
# include custom forms in the where condition list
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
* Exit the database, the `template.txt` should be in the current directory.