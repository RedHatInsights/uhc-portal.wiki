Red Hat OpenShift Service on AWS (ROSA) [and OSD] clusters is currently developing a hibernation feature, allowing clusters to be shut down and resumed. 

## Availability

OCM Hibernate is currently under "[Technology Preview](https://access.redhat.com/support/offerings/techpreview)" status and is not GA...yet.

Article: [Technology Preview: Hibernating and Resuming ROSA Clusters](https://access.redhat.com/articles/7012966)

In order to access Cluster Hibernation feature, you must have a organizational capability in [https://gitlab.cee.redhat.com/service/ocm-resources/-/blob/master/data/uhc-stage/orgs/](https://gitlab.cee.redhat.com/service/ocm-resources/-/blob/master/data/uhc-stage/orgs/ "Follow link")

```
capabilities: 
  - key: capability.organization.hibernate_cluster
    value: "true"
```

## Usage

Hibernate and Resume work on the following cluster types:

* OSD - CCS - AWS
* OSD - CCS - GCP
* Rosa Classic

Hibernate/Resume has not yet been implemented for Rosa HCP.

### Hibernate a cluster

1. Create an OSD or Rosa Classic cluster, wait until it gets into a Ready state.
2. In the Cluster List row actions for the cluster, select "Hibernate Cluster"

![image](https://github.com/user-attachments/assets/c5cc29fe-6e79-455d-b310-ccd17c21e3d6)
3. In the Hibernate cluster dialog, click on "Hibernate cluster" button.

![image](https://github.com/user-attachments/assets/b4a41edf-46a1-4207-b4f7-d606cf9af589)

The cluster will go thru "Powering down" and then "Hibernating"

### Resume a cluster

1. In the cluster list row actions for the cluster select "Resume from Hibernation"

![image](https://github.com/user-attachments/assets/92c2ef32-b762-44a3-b53c-34ba51f91ec3)
2. In the Resume from hibernation dialog, click on "Resume cluster"

![image](https://github.com/user-attachments/assets/4cc2e066-7e23-4779-ba7f-458beda066d1)

The cluster will go thru "Resuming" and then to "Ready (limited support)".
 


