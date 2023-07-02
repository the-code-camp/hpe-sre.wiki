## Running Grafana

In this training, we will use [Docker](https://www.docker.com/) to run Grafana, as this keeps the setup process simple and interoperable.

Download and run Grafana 8.3.4 using Docker:

```code
docker compose -f grafana.yml up -d
```

You should now be able to reach Grafana on http://localhost:3000/, which should show a login page:

Grafana login page screenshot

To log in, you can use the default administrator credentials:

User: `admin`
Password: `admin`
Grafana will then show you a prompt to set a new password:

Grafana new password prompt

You may either set a new password at this point or simply press `"Skip"` to keep the default credentials for now.

You should then see the Grafana start page.
