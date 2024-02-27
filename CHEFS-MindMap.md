_This documentation is no longer being updated. For the most up to date information please visit our [techdocs](https://mvp.developer.gov.bc.ca/docs/default/component/chefs-techdocs?utm_source=chefs-wiki&utm_medium=web&utm_campaign=retirement-notice-chefs)_

```mermaid
mindmap
  root((Form Design and Submission))
    Login
    ::icon(fas fa-book)
        Access Management Services
            Keycloak
            Siteminder
            Azure Active Directory
        Authentication
            Identity Providers
        Authorization
        Delegation
    Document Generation
    ::icon(fas fa-book)
      Template Management
      Common Object Management Service
        Object Storage
        Minio
        AWS S3
    Payment Services
    ::icon(fas fa-book)
        Send Payment
        Receive Payment
        Reconciliation
    Notify
    ::icon(fas fa-book)    
      Azure Exchange SMTP
      NotifyBC
      Common Hosted Email Service
        Apps.smtp.gov.bc.ca
      AWS Simple Messaging
      Subscription
    Workflow
    ::icon(fas fa-book)     
        Camunda
    Rules Engine
    Event Streaming /</br> Message Queue
        Kafka
        Redis
    Visualization
    ::icon(fas fa-book) 
        Business Intelligence
            Metabase
            Redash
            Power BI
        Site Reliability Monitoring
        Web Analytics
            Snowplow / Looker
```        
