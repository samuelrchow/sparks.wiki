Modern application teams can follow a number of best practices to keep deployment risks to a minimum:

* **Use a deployment checklist**. For example, an item on the checklist may be to "backup all databases only after app services have been stopped" to prevent data corruption.

* **Adopt Continuous Integration (CI)**. CI ensures code checked into the feature branch of a code repository merges with its main branch only after it has gone through a series of dependency checks, unit and integration tests, and a successful build. If there are errors along the path, the build fails and the app team is notified. Using CI therefore means every change to the application is tested before it can be deployed. Examples of CI tools include: CircleCI, Jenkins.

* **Adopt Continuous Delivery (CD)**. With CD, the CI-built code artifact is packaged and always ready to be deployed in one or more environments. Read more in our Low-Risk Continuous Delivery eBook.

* **Use standard operating environments (SOEs) to ensure environment consistency**. You can use tools like Vagrant and Packer for development workstations and servers.

* **Use Build Automation tools to automate environment builds**. With these tools, it’s often simple to click a button to tear down an entire infrastructure stack and rebuild from scratch. An example of such tools is CloudFormation.

* **Use configuration management tools** like Puppet, Chef, or Ansible in target servers to automatically apply OS settings, apply patches, or install software

* **Use communication channels** like Slack for automated notifications of unsuccessful builds and application failures

* **Create a process for alerting the responsible team on deployments that fail**. Ideally you’ll catch these in the CI environment, but if the changes are deployed you’ll need a way to notify the responsible team

* **Enable automated rollbacks for deployments that fail health checks**, whether due to availability or error rate issues.