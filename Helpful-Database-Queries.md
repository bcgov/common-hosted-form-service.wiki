[Home](.) > [Developer](Developer) > [DevOps](DevOps) > **Helpful Database Queries**
***

Sometimes it's necessary to run queries against the database to help solve a problem. Be sure to port-forward from a replica (read-only) database pod so that:
1. You don't accidentally change data
1. Your queries don't add CPU/memory load to the primary database pod that CHEFS uses

```bash
oc -n [NAMESPACE] port-forward svc/patroni-master-readonly 54321:5432
```

Some helpful queries are:

#### The number of submissions for a form

Gets the number of non-draft and non-deleted submissions and groups them by version. This is useful when someone says they did an export but it was empty - there may be no submissions for the version they're exporting!

```sql
select version, count(*) from form_submission join form_version on form_submission."formVersionId" = form_version.id
	where form_version."formId" = '${formId}'
	and form_submission.draft = false and form_submission.deleted = false
	group by version order by version;
```
