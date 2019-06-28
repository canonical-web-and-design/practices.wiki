#  First step

## Domain name

- Get a domain name: `example.com` with a sub domain for staging `staging.example.com`
- Open an rt and require:
  - to point the domain to the prod-comms k8s cluster
  - to get the tls certificates as secret with this format: `example-com-tls` in the production namespace and `staging-example-com-tls` in the staging namespace.

## Jenkins

Create 2 jenkins jobs:
 
- Staging:
  - Create a [new job](https://jenkins.canonical.com/webteam/view/all/newJob).
  - The title should have this format: `deploy-to-staging.example.com`
  - Copy from another staging project this one for example: `deploy-to-staging.multipass.run`
  - Press ok
  - In the settings page of the job change the repository URL with the correct one: https://github.com/canonical-web-and-design/example.com.git 
- 

# 