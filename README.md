# Pump Station Digital Twin

This repository contains an educational pump-station digital twin: a simulated
physical process, an OpenPLC controller, an operator HMI, and a telemetry
bridge to Azure Digital Twins. Azure infrastructure and a GitHub Actions
deployment workflow are included.

Use this project only in an Azure subscription and network that you own or are
authorized to administer. Modbus TCP does not authenticate clients. Keep the
deployment isolated, limit access to the HMI and PLC, and do not expose control
services to the public internet.

## What is in the repository

| Path | Purpose |
|---|---|
| `sim-plc/simulator/` | Pump and pressure process model, demand profiles, and a Modbus TCP server on port 5020 |
| `sim-plc/plc/` | OpenPLC runtime image, lead/lag Structured Text program, ladder project, and PLC deployment helper |
| `hmi/` | Operator web interface on port 8000; polls and controls the PLC over Modbus TCP port 502 |
| `bridge/` | Reads PLC telemetry and updates Azure Digital Twins |
| `models/` | DTDL models for the station and centrifugal pumps |
| `infrastructure/` | Bicep templates for networking, Azure resources, Container Apps, and an engineering workstation |
| `sim-plc/tests/` | Process-model and closed-loop PLC tests |
| `hmi/tests/` | HMI API closed-loop tests |
| `.github/workflows/deploy-pump-station-dt.yml` | CI and Azure deployment workflow |

The Azure deployment provisions an internal-VNet Container Apps environment for
the simulator, another for OpenPLC, and a supervisory environment for the HMI
and telemetry bridge. It also provisions Azure Container Registry, Log
Analytics, Azure Digital Twins, IoT Hub, and a Windows engineering workstation.
The IoT Hub is provisioned as infrastructure; the bridge in this repository
updates Azure Digital Twins directly.

## Before deploying to your Azure tenant

### Requirements

- An Azure subscription with permission to create the resources in
  `infrastructure/`.
- A GitHub fork or copy of this repository.
- A GitHub Actions deployment identity configured for OpenID Connect (OIDC)
  federation. The workflow uses `azure/login`; it does not need a client
  secret.
- GitHub Actions secrets listed below.
- A current public IPv4 address for the workstation RDP allowlist.
- Awareness of the Azure costs: this deployment includes a Windows VM, Azure
  Digital Twins, an S1 IoT Hub, Container Apps, a Container Registry, and Log
  Analytics. Review current pricing and delete the resource group when finished.

The workflow expects its resource group to exist before it runs. The deployment
identity needs permission to deploy the Bicep resources and create the Azure
Digital Twins role assignment for the bridge's managed identity. Scope those
permissions as narrowly as your organization's deployment policy allows.

### Customize resource names and location

The current workflow is configured for the repository author's lab:

- Resource group: `rg-pump-station-lab`
- Azure region: `eastus2`
- Resource prefix/environment: `pump-station` / `lab`
- Container Registry: `pumpstationacrlab`
- Azure Digital Twins instance: `pump-station-adt-lab`

Before deploying, update the workflow's top-level `env` values in
`.github/workflows/deploy-pump-station-dt.yml` and keep them consistent with
the `prefix` and `environment` parameters passed to the Bicep templates. The
workflow also refers to resource names directly in later deployment steps
(including the Container Apps environments and VNet); update those references
if you change the prefix or environment. Container Registry names must be
globally unique and follow Azure naming rules.

Create the resource group in the chosen region. For example, after changing the
region and group name to your values:

```bash
az login
az account set --subscription "<subscription-id>"
az group create --name "rg-pump-station-lab" --location "eastus2"
```

Register any Azure resource providers required by the templates if your
subscription has not registered them yet. The workflow and Bicep deployment
errors will identify missing provider registrations.

### Configure GitHub Actions

In the GitHub repository, configure an Entra ID application or service
principal with a federated credential matching the repository and deployment
ref (for example, `repo:OWNER/REPOSITORY:ref:refs/heads/main`). Add the
following **Actions secrets**:

| Secret | Value |
|---|---|
| `AZURE_CLIENT_ID` | Client/application ID of the OIDC deployment identity |
| `AZURE_TENANT_ID` | Microsoft Entra tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Subscription containing the deployment |
| `RDP_SOURCE_ADDRESS_PREFIX` | Your public IPv4 address in CIDR `/32` notation, for example `203.0.113.10/32` |
| `WORKSTATION_ADMIN_PASSWORD` | Strong Windows VM administrator password; do not commit it to the repository |

The workstation deployment requires both workstation secrets. The workflow
validates that the RDP rule is restricted to exactly one IPv4 `/32` address.
If you do not want a public workstation, edit the workflow to omit the
`deploy-workstation` job and adjust the VNet/workstation resources to match
your access design before deploying.

## Deploy

The workflow runs CI tests, provisions the base infrastructure, builds and
pushes the container images, deploys the Container Apps, initializes the
Digital Twins graph, and deploys the engineering workstation. It runs on pushes
to `main` and can also be started manually from **GitHub → Actions → Deploy
Azure Pump Station Digital Twin**.

1. Push your customized copy to `main` or start the workflow manually.
2. Follow the workflow run and resolve any failed stage before proceeding.
3. Wait for all deployment jobs to complete. Initial Azure deployments may
   take several minutes.
4. The HMI and OpenPLC are reachable from within the VNet, not intended as
   public-facing services. Connect to the engineering workstation using RDP
   from the `/32` address you configured.
5. From the workstation, open the HMI's Container App URL. Find its FQDN in
   the Azure portal under the `pump-station-hmi` Container App, or with:

   ```bash
   az containerapp show \
     --name pump-station-hmi \
     --resource-group rg-pump-station-lab \
     --query properties.configuration.ingress.fqdn \
     --output tsv
   ```

   Open `https://<returned-fqdn>` from the workstation. The app is in an
   internal Container Apps environment, so access depends on being inside the
   VNet and its DNS being configured.
6. To open the adversary web page, find the FQDN for 'pump-station-adversary'
in the same way. Try out the different attacks and observe their effects.

The exact names in these examples match the repository's current workflow.
Use your customized names if you changed the prefix, environment, or resource
group.

The adversary app is not needed to run the digital twin. Keep it stopped and
do not expose it beyond an isolated, authorized lab. The normal demonstration
and tests below use the simulator, PLC, HMI, and telemetry bridge.

## Exercise and verify the digital twin

### HMI

On the HMI webpage, accessed through the Engineering Workstation's browser, 
verify that the PLC link and field I/O are healthy, and observe
pressure, demand, pump state, lead/lag role, alarms, trends, and PLC heartbeat.
The HMI supports normal operator actions such as changing the operating mode,
lead selection, setpoints, and alarm acknowledgement. The PLC is authoritative:
it clamps settings and reports the values it retains.

For a first check, leave the station in Auto and observe the default 50% demand.
The PLC should start its lead pump; pressure should rise and settle. Use the
HMI to inspect settings and status. Avoid changing settings outside the
documented range or leaving the station in an unintended mode.

### Adversary

On the Adversary's webpage, accessed through the Engineering Workstation's browser, 
test out the different attacks and observe their effects on the environment. 
Try implementing security controls that protect the system against the attacks.



### Logs and health

Container App logs are sent to the Log Analytics workspace configured by the
deployment. Check the Azure portal's Container App **Log stream** or **Logs**
view to diagnose startup, PLC connectivity, and bridge authentication. The
simulator, PLC, HMI, and bridge each need to be running for the full loop:

```text
simulator (Modbus TCP :5020) <-> OpenPLC (Modbus TCP :502)
                                      ^                 |
                                      |                 +--> HMI (:8000)
                                      +--------------------- telemetry bridge --> Azure Digital Twins
```

## Important safety and security notes

- This is a lab digital twin, not a production control system.
- Modbus TCP has no built-in authentication or encryption. Network isolation
  and restrictive firewall rules are essential.
- Do not publish the PLC, simulator, or control UI to the public internet.
- The HMI has no user login. Limit access to the private lab network.
- The deployment creates a public IP for the Windows workstation; RDP is
  restricted to the configured public IPv4 `/32`. Keep that address current
  and remove the public access when it is no longer needed.
- The adversary component is not required for normal operation. Do not start
  it or use its controls against systems you do not own or have explicit
  authorization to test.
- Azure resources may continue incurring charges while they exist, even if
  the application is idle.

## Remove Azure resources

When finished, delete the resource group only after confirming that it contains
no resources you need to keep. This removes the deployment's resources and
data:

```bash
az group delete --name "rg-pump-station-lab" --yes --no-wait
```
