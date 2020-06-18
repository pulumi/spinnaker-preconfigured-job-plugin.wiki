Welcome to the spinnaker-preconfigured-job-plugin wiki!

> Looking for info on how to publish a new release? See [[Publishing a new release]].

### How does this plugin work?

Spinnaker's plugin framework offers "extension points". Extension points are exactly what they sound like. They are points where you can write a custom extension. Your extension is provided to the framework by means of a "plugin". Spinnaker utilizes [pf4j](https://github.com/pf4j/pf4j); a plugin framework for Java. Spinnaker currently has two [documented points of extension](https://www.spinnaker.io/guides/developer/plugin-creators/overview/#finding-an-extension-point).

This plugin utilizes the [`PreconfiguredJobConfigurationProvider`](https://github.com/spinnaker/orca/blob/master/orca-api/src/main/java/com/netflix/spinnaker/orca/api/preconfigured/jobs/PreconfiguredJobConfigurationProvider.java) extension point. The reason for this is because of the way Pulumi works _today_:

* Pulumi needs the execution environment to contain the Pulumi CLI.
* Pulumi also needs the language runtime for each supported language: `nodejs`, `python`, `go`, and `dotnet` at the time of this writing.

Other important requirements are:
* The Pulumi app (authored in one of the aforementioned languages) also needs to be downloaded from a remote VCS.
* Pulumi supports several [cloud providers](https://www.pulumi.com/docs/intro/cloud-providers/) and each one has different requirements for credentials.

In Spinnaker a pre-configured job can be executed in a Kubernetes cluster as a batch job. This plugin uses that built-in mechanism through the `PreconfiguredJobConfigurationProvider` extension point, allowing users to specify the container to execute as well as the various input parameters. The plugin mechanism allows end-users to not have to manually edit their [Orca profile](https://www.spinnaker.io/guides/operator/custom-job-stages/#creating-a-custom-job-stage).

For more examples on writing plugins for Spinnaker, please check out the [Spinnaker Plugin Examples](https://github.com/spinnaker-plugin-examples) repo.