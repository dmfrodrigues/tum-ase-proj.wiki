We have two deployment environments: staging and production.

### Staging

Staging environment is set up in the VM in path `/deployments/stag`. The router of the staging deployment is running in port 8002. Staging is accessible via browser at http://tum-ase.westeurope.cloudapp.azure.com:8002.

To deploy any commit to staging, navigate to the pipeline that was created when you pushed the commit, and manually run job `deploy-stag`.

### Production

Production environment is set up in the VM in path `/deployments/prod`. The router of the production deployment is running in port 80. It is accessible via browser at http://tum-ase.westeurope.cloudapp.azure.com.

A deployment to production is automatically triggered by a push to branch `master`.
