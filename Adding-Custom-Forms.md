[Custom form commit](https://github.com/i-Sight/config_acps_v5/commit/8b46d61104eac9fbac96d17fa4118f60f141c529#diff-2c795c39649c8d5ac3dc4ef1590fde6f)

[Custom form with file attachments](https://github.com/i-Sight/config_fairbanks_v5/commit/93a89c3af71e6edbdc03df2c6d3033841511800a)

### Entity
* `config/custom-forms/sys_incident.js`
* `entities/incident/acl.js`
* `entities/incident/grids.js`
* `entities/incident/index.js`
* `entities/incident/rules.js`
* `entities/incident/validation.js`


### Model/View
* `public/models/incident-model.js`
* `public/templates/custom-forms/incident-details-tmpl.dust`
* `public/templates/custom-forms/incident-tmpl.dust`
* `public/templates/custom-forms/new-incident-tmpl.dust`
* `public/views/custom-forms/incident-view.js`


### Roles
* `config/roles/analyst/options.analyst-all.json`
* `config/roles/case-manager/options.case-manager-all.json`
* `config/roles/read-only/options.read-only-all.json`
* `config/roles/system-administrator/options.system-administrator-all.json`


### Form
* `config/form-layouts/incident-details-form.js`


### Transalations
```javascript
		{
			groupName: 'sys/interview',
			caption: 'Interview',
			subgroups: [
				{
					subgroupName: 'actions',
					caption: 'Actions',
					translations: {
						'created': 'Created Interview',
						'updated': 'Updated Interview'
					}
				}
			]
		},
		{
			'sys_interview': 'Interview'
		}
```