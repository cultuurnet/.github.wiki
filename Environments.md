# Environments

publiq vzw provides various environments for its projects and products. These environments closely resemble the production environments in terms of supporting components. This is done to safely develop and thoroughly test new functionalities, ensuring the reliability of the code and applications before making them available to end users.

For developers working on third-party services related to the UiT-gamma, test environments are made available with a representative set of test data. This allows for comprehensive end-to-end testing of new integrations.

![Environments overview](./assets/images/Environments.png)

## Definition

### Development - for internal developers
The development environment is located on a developer's computer. This environment strives to mimic, as much as possible, the supporting components of other environments (e.g., through the use of virtual machines). It's a completely isolated sandbox that provides developers with the freedom to develop new functionality without risks.

Typically, this functionality is developed in separate "feature branches" that isolate changes and allow for clear reviews by other developers. After the review, the code is usually merged into the main branch of the version control system, and the deployment process can begin. For features that are difficult to test in isolation (including integration with external systems), feature branches may sometimes be further used in subsequent environments (e.g., acceptance). This always happens in mutual agreement.

Application data can be added via a scripted process or can be entered by the developer themselves.


