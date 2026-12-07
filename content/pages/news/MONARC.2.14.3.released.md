Title: MONARC 2.14.3 released
Date: 2026-12-04
Category: monarc
Tags: monarc, new-release
Summary: Release 2.14.3 of MONARC with PHP 8.4 support and deployment using Docker images

Version 2.14.3 introduces PHP 8.4 support and deployment using prebuilt Docker images for FrontOffice and BackOffice. The accompanying ansible-ubuntu v1.0.1 release supports both native installations and container deployments.

### New

- [Support for PHP 8.4](https://github.com/monarc-project/MonarcAppFO/issues/599).
- Deployment using Docker images for FrontOffice and BackOffice, using application images published to the GitHub Container Registry (GHCR).
- The `publicHost` parameter is now mandatory in the application configuration.

## Documentation

The [User guide HTML](/documentation/user-guide/) and [PDF](/assets/files/guides/user-guide.pdf) describe the application features. Installation and update instructions are available in the [technical guide](https://monarc.lu/documentation/technical-guide/).

## Updating

Follow the standard [MONARC update guide](https://monarc.lu/documentation/technical-guide/#monarc-update).

> **Important:** FrontOffice and BackOffice require **PHP 8.4.28 or later within the 8.4 series**. For native installations, ensure that both the CLI interpreter and the PHP runtime serving web requests use the required version. For linked FO/BO installations, update BackOffice to **v2.14.3** together with FrontOffice.

### Application configuration

Set `publicHost` to the application's complete public base URL, including any installation path. It is used to generate absolute links, including password reset links. For example, a BackOffice served under `/bo/` needs:

```php
'publicHost' => 'https://monarc.example.org/bo',
```

The updated Ansible templates generate this setting from the deployment configuration.

### Ansible deployment

Update [ansible-ubuntu to v1.0.1](https://github.com/monarc-project/ansible-ubuntu/releases/tag/v1.0.1){:target="_blank"} before deploying this release. It includes:

- Installation of PHP 8.4 and the required PHP extensions for native deployments.
- Updated application configuration templates, including the required `publicHost` setting.
- Deployment of **both FrontOffice and BackOffice as Docker containers**, using prebuilt GHCR application images and dedicated Ansible playbooks. See the [GHCR deployment guide](https://github.com/monarc-project/ansible-ubuntu/blob/v1.0.1/ghcr/README.md){:target="_blank"} for setup and deployment instructions.
- An optional static maintenance page on the reverse proxy during native application deployments.

For native deployments using the existing cron wrapper, enable maintenance for an individual run from the `playbook` directory:

```bash
./cronjob.sh -e monarc_maintenance=true
```

Maintenance is disabled by default. When enabled, the reverse proxy serves the maintenance page during deployment, and the wrapper restores normal routing afterwards, including when Ansible reports a deployment failure.

More details are available in the [FrontOffice v2.14.3 release notes](https://github.com/monarc-project/MonarcAppFO/releases/tag/v2.14.3){:target="_blank"}.

## Local installation (Docker + application)

MONARC FrontOffice can also be installed locally using Docker and the application utility for configuring and updating the tool.

To install the application:

- Install Docker on your system.
- Download the appropriate application package for your operating system from [the application downloads](https://vm.monarc.lu/apps/){:target="_blank"}.
- Follow the setup instructions included with the package.

For detailed installation steps, refer to the [local application documentation](https://monarc.lu/documentation/technical-guide/#end-user-app).

## MONARC BackOffice application

BackOffice **v2.14.3** is available alongside this FrontOffice release, with PHP 8.4 support, deployment using Docker images and the required `publicHost` configuration. See the [BackOffice v2.14.3 release notes](https://github.com/monarc-project/MonarcAppBO/releases/tag/v2.14.3){:target="_blank"} for details.
