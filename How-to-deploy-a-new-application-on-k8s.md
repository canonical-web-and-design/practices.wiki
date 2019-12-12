# Domain name

- Get a domain name: `example.com` with a sub domain for staging `staging.example.com`
- Open an rt and require:
  - to point the domain to the prod-comms k8s cluster
  - to get the tls certificates as secret with this format: `example-com-tls` in the production namespace and `staging-example-com-tls` in the staging namespace.

# Jenkins

Create 2 jenkins jobs:
 
## Staging

- Create a [new job](https://jenkins.canonical.com/webteam/view/all/newJob).
- The title should have this format: `example.com-staging`
- Copy from another staging project this one for example: `multipass.run-staging`
- Press ok
- In the settings page of the job change the repository URL with the correct one: https://github.com/canonical-web-and-design/example.com.git 
- In the build script change the line: `export staging_domain="staging.multipass.run"` to `export staging_domain="staging.example.com"`

> If the repository is **private**: go on the repository of the project on GitHub. On `Settings -> Collaborators and Teams`, add the team `Bots`. This will allow our bot on Jenkins to have read and write access on the repository.    

##  Production

- Create a [new job](https://jenkins.canonical.com/webteam/view/all/newJob).
- The title should have this format: `example.com-production`
- Copy from another staging project this one for example: `multipass.run-production`
- Press ok
- In the build script change the line: `export production_domain="multipass.run"` to `export production_domain="example.com"`

# k8s configurations

- On [this repository](https://github.com/canonical-web-and-design/deployment-configs) you need to add the configurations for the new service.
- Locally run the script (included in the deployement project): `./create-project example.com`
- It will generate a new yaml file under the `sites` folder.
- Take a look into the configuration and make sure it is ready. If you want to make changes into the configuration [here is document](https://github.com/canonical-web-and-design/deployment-configs/blob/master/sites/README.md) about the possibles properties to use.
- Open a pull request with files generated.
- If you want to add sentry you can check [here](#extra-step-add-sentry-to-your-project)

# Apply the configurations

- Once all those steps are done we need to deploy the configurations.
- On [this staging job](https://jenkins.canonical.com/webteam/job/apply-staging-deployment-configs/) go on the configuration and add those lines to the build script:

```sh
kubectl apply --namespace staging --filename services/example-com.yaml
kubectl apply --namespace staging --filename ingresses/staging/staging-example-com.yaml
```

- If the script goes well update the lines with this:

```sh
update_service example-com
kubectl apply --namespace staging --filename ingresses/staging/staging-example-com.yaml
```

- Do the same in the [production job](https://jenkins.canonical.com/webteam/job/apply-production-deployment-configs/).

# Add the site to releases.demo.haus

Submit a PR to update [releases.demo.haus](https://releases.demo.haus) with the new domain - like [this one for microstack.run](https://github.com/canonical-web-and-design/releases.demo.haus/pull/24).

# Add sentry to your project

- On our [instance of sentry](https://sentry.is.canonical.com/) create a new project that should be part of the team #web
- The name should be on this format: `examplecom`
- On the settings of the project get the DSN.
- On the k8s cluster add in the secret `sentry-dsn` the key-value: `example-com: DSN` in the namespaces staging and production
- On the deployement configurations generated previously add in the service file: `services/example-com` this configuration under the container section (see [example](https://github.com/canonical-web-and-design/deployment-configs/blob/master/services/jp-ubuntu-com.yaml)):

```yaml
         env:
            - name: SENTRY_DSN
              valueFrom:
                secretKeyRef:
                  name: sentry-dsn
                  key: example-com
```

- Run again the jobs to apply the configuration once the pull request is merged ([staging](https://jenkins.canonical.com/webteam/job/apply-staging-deployment-configs/) and [production](https://jenkins.canonical.com/webteam/job/apply-production-deployment-configs/)). 

# Set Jenkins webhook
Go to the projects GitHub settings and set up a new webhook for the push event.
If you don't have the URL/credentials ask someone from the base-squad for them.

# End!

- Deploy your service with the jobs that you created!