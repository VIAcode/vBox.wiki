## Vulnerabilities Recommendations
vBox supports Defender for Cloud's recommendations related to vulnerabilities and secrets findings.

The following recommendations were inverted so that each finding (check) inside them became a separate recommendation in vBox:

1. Azure Resource Manager deployments should have secrets findings resolved
1. EDR configuration issues should be resolved on virtual machines
1. Machines should be configured securely (powered by MDVM)
1. Machines should have secrets findings resolved
1. Machines should have vulnerability findings resolved
1. SQL databases should have vulnerability findings resolved
1. SQL servers on machines should have vulnerability findings resolved
1. System updates should be installed on your machines (powered by Azure Update Manager)
1. Vulnerabilities in security configuration on your Linux machines should be remediated (powered by Guest Configuration)
1. Vulnerabilities in security configuration on your Windows machines should be remediated (powered by Guest Configuration)

This allows for more granular vulnerability issue addressing and transparent vBox task management.

Link to the full list (~2000) of newly added recommendations: [Vulnerability-Findings-Recommendations.xlsx](https://github.com/VIAcode/vBox/blob/main/Docs/Security/Vulnerability-Findings-Recommendations.xlsx)