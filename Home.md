# Kubernetes Best Practise 

The purpose of this document is to assist in the preparation of basic checks before moving to production in K8s

 ## User's access to the Cluster
 * In K8s configmap, creating each user is a risky process. We can deal with this by using the RBAC concept.
 * Disable API server public endpoint access, It helps to prevent access to the cluster from outside the network.

## POD Termination
###  Graceful Pod Shutdown
* Default 30sec
* Prestop hooks
