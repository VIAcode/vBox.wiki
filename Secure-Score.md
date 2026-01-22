## What is "Secure Score"?
Secure Score KPI is a measurement of an organization's security posture within the Microsoft ecosystem. It provides a numerical score and actionable recommendations to help proactively improve your security defenses and reduce risk. A higher score indicates a stronger security posture and better protection against threats.

**Secure Score** consists of the following sub-scores:
1. Infrastructure
1. Apps
1. Identity
1. Data
1. Devices

<img width="900" height="325" alt="image" src="https://github.com/user-attachments/assets/3dddef07-7a8d-4c83-82ac-f2bf946c4c9d" />

## How Secure Scores are calculated

### Infrastructure

**"Secure Score: Infrastructure" relies on Microsoft Defender for Cloud internal calculation and uses it as a data source.**

It is calculated at the "Security control" level. The equation for determining the score for a security control is:

<img width="628" height="43" alt="image" src="https://github.com/user-attachments/assets/84a7c0de-a65f-441a-9f26-b3b1ee21deda" />

The current score for each control is a measure of the status of the resources within that control. Each individual security control contributes toward the secure score, and each resource affected by a recommendation within the control contributes toward the control's current score. The secure score does not include resources found in preview recommendations.

For example, the maximum score of 6 is divided by 78 because that's the sum of the healthy and unhealthy resources. So, 6 / 78 = 0.0769. Multiplying that by the number of healthy resources (4) results in the current score: 0.0769 * 4 = 0.31.

### Apps, Identity, Data, Devices
**These secure score values are obtained from the Microsoft Defender XDR product.**

Each recommendation is worth a certain number of points, and most are scored in a binary fashion. If you implement the recommended action, such as creating a new policy or turning on a specific setting, you get 100% of the points. For other recommended actions, points are given as a percentage of the total configuration.

For example, a recommended action states you get 10 points by protecting all your users with multifactor authentication. You only have 50 of 100 total users protected, so you'd get a partial score of five points (50 protected / 100 total * 10 max pts = 5 pts).

### Total Secure Score
The total "Secure Score" is an average value between the Infrastructure Score and the combined score for Apps, Identity, Data, and Devices.

Secure Score = (Infrastructure + Defender XDR Scores) / 2

## How to Get It
**Secure Score: Infrastructure** is included by default in the Secure Score and will be calculated once the "Security Features" setting is enabled for a "Customer".
**Apps, Identity, Data, Devices** secure scores will be included in the Secure Score after enabling the "Defender XDR Integration" setting for a "Customer".

<img width="376" height="215" alt="image" src="https://github.com/user-attachments/assets/8b2da5b7-615f-40a1-9102-98b91629ee2e" />

For "Defender XDR Integration" setup instruction, see [MS Defender XDR integration](https://github.com/vBox-Cloud/vbox-docs/wiki/MS-Defender-XDR-integration)

## Where to See It
### Security Summary
There is a Secure Score widget on the Security Summary page that displays the current Secure Score value, the change over the last 30 days, and a sub-score breakdown:
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/f9c5cf80-342a-4e90-a777-52a711bd8f8e" />

### Security Recommendations
The KPI Panel contains the current Secure Score value with a sub-score breakdown.
<img width="900" height="421" alt="image" src="https://github.com/user-attachments/assets/235aa54c-cc04-4a9a-8b8c-cb0b72bc16a5" />

You can filter the list of recommendations by selecting a "Secure Score: X" scope, where X is one of the sub-scores, to see only recommendations that affect that specific score.

The Potential Score Increase column shows how much it will impact the score once completed:

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/f80a9b80-af7a-46e1-89e7-60c4bcda48a9" />




