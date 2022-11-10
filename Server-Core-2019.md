### Setup

After configuration, I entered powershell (using the command powershell) to install and configure AD services.

To install AD services, enter the command:

>Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install the AD Forest using:

>Install-ADDSForest -DomainName *domain_name*
