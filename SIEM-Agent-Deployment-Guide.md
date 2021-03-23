# Most Popular Deployment Tool for Admins

We are currently assuming people go with Group Policy. Other known deployment methods are ServiceNow and JAMF.

## Deployment Process

1. The admin sets up a SIEM. Sentinel or Splunk or ELK or QRadar
1. They set up a ChainKit account through Portal. (Portal Screenshots from Anu/Jay)
1. They get a private endpoint for downloading hardened configurations and this is used to glue siem and agent policies. They also get a clientKey which is secret and only shown to the administrator.
1. How are they installing? First, a Smoke Test / Tryout.
    * Smoke Test/Tryout\
    Download agent from https://download.chainkit.com/ \
or only from within the portal: \
https://customer-url-hardening.chainkit.com/download?key=clientId
    * We give a MSI file or EXE file. MSIs are preferred for group deployment.
    ```cmd
    msiexec /i "Setup-Chainkit-SIEM-20211201-598327853289057.msi" /quiet
    WRAPPED_ARGUMENTS="/SETUP_URL=http://customer-url-hardening.chainkit.com/download?key=clientId”
    ```
    * Dotnet Service is created: Chainkit-SIEM-20211201-598327853289057
    * Start/Stop - Use EDR best practises
    * Admin Deployment
        * Setup Group Policy running MSIExec \
        A sample guide for MSIExec is here: [Deploy Lansweeper Agent](https://ethanthekiwi.wordpress.com/2020/04/25/deploy-lansweeper-agent-with-an-msi-and-group-policy/)
1. How does the update/patch process work?
    * Admin downloads new Chainkit-SIEM-20220401-fabcde3522523532.msi
    * Setup Group Policy to Stop Service
    * Run    
    ```cmd
    msiexec /i "Setup-Chainkit-SIEM-20220401-fabcde3522523532.msi"
            /quiet WRAPPED_ARGUMENTS="/SETUP_URL=http://customer-url-hardening.chainkit.com/download?key=clientId"
    ```
    * MSI uploads new binaries, creates a new service item (versioned) and starts.
    * Admin uninstalls old service agent.
