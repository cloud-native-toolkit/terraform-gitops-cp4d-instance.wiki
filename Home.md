#beta notes:

## A few disclaimers you should know:
* This is a beta release intended to unblock those of you who are blocked.  It works, but it is not in optimal or final state.  There are chunks commented out still, that need to be cleaned up.
* If you install it into a cluster that other other CP components, it is very likely that you will run into conflicts.
* Destroy/deletion does not delete cleanly.  It leaves operators, CSVs, CRs, OperatorGroups, and other things in the cluster.  This seems to be the norm for for Cloud Pak deployments.  Deleting the project/namespace doesn’t completely clean things up either.  When you recreate the project/namespace, some artifacts will show up again.  If you want to fully delete it, there are manual steps, but I haven’t figured them all out yet.  These remaining artifacts can affect subsequent reinstallation, or other cloud pak deployments.
* There are still conflicts in the dependencies for the CP4D module.  The offenders have been commented out, but we still need to work through them.
* This requires portworx or OCS to be pre-installed in the cluster.  It won’t install storage options for you.   I have only tested with portworx so far.

## Conflicts that you should be aware of:
* Some of the modules are doing more than their description implies.  A few instances below…
* One of the modules is installing an a slightly older version of Foundation/Common services.  I think this is coming from the cp-catalog module, but I’m not 100% certain.  Until this is resolved and decoupled, do not run the cp-foundation module, otherwise you will run into a conflict with foundation/common services, and ZenService will not start.  
* The cp-catalog module is reusing the Ibm-catalogs helm chart in the toolkit-charts repo.  This module also installs some of the CP4D catalog sources (for example, the DB2U catalog source), which was also being done by the cp4d-operator module.   For now, it has been commented out in the cp4d-operator module so that it won’t create conflicts.
* I originally bundled all of the cp4d catalog sources with the cp4d operator.  It turns out this can cause problems too, so I will be moving all of the catalog sources to a separate module… possibly into the cp-catalog module, which will also require them to be added to the Ibm-catalogs helm chart.

## Other things you should know:
* You can see how I’ve got the module running by looking at the test/stages for the cp4d-operator module: https://github.com/cloud-native-toolkit/terraform-gitops-cp4d-instance/tree/main/test/stages
* If all goes well, this module takes 45-60 minutes to complete the tests successfully.  If there are delays, the timeouts can go over 90 minutes.
* This needs 3 namespaces (the test scenario creates them all)… Ibm-common-services for shared operators & cp internals.  Cpd-operators will contain the cpd and ZenService operators, and the namespace where this module is targeting will contain the ibmcpd instance.  (In the testing, this is gitops-cp4d-instance namespace.).  Currently all of these are being created in 1 file, plus the pull secret in each namespace, but they should be broken out into separate files to follow our conventions.
* This module, with its dependencies does a lot.  You have to define depends_on declarations to force a sequential execution with terraform. If you don’t do this, you will get rate-limiting errors with the GitHub APIs, which will ultimately cause the validation script to timeout and fail.  Sean is already working on a solution to our rate-limiting issues.