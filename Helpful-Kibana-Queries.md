[Home](.) > [Developer](Developer) > [Deployment](Deployment) > **Helpful Kibana Queries**
***

The OpenShift Container Platform offers a Kibana interface for viewing that previous week of logs. Some helpful queries are:

#### Application 500 Errors:

`kubernetes.namespace_labels.environment:prod AND kubernetes.container_name.raw:app AND message:"\"statusCode\":500"`

#### Application Problems:

`kubernetes.namespace_labels.environment:prod AND kubernetes.container_name.raw:app AND level:/error|warn/`

#### Database Problems:

`kubernetes.namespace_labels.environment:prod AND kubernetes.container_name.raw:postgresql AND level:/error|warn/`

**[Back to top](#top)**