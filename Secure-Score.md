## What is "Secure Score" ?
Secure Score KPI is a measurement of organization's security posture within the Microsoft ecosystem. It provides a numerical score and actionable recommendations to help proactively improve your security defenses and reduce risk. A higher score indicates a stronger security posture and better protection against threats. 

**Secure Score** consist of following sub scores:
1. Infrastructure
1. Apps
1. Identity
1. Data
1. Devices

<img width="900" height="325" alt="image" src="https://github.com/user-attachments/assets/3dddef07-7a8d-4c83-82ac-f2bf946c4c9d" />

## How Secure Scores are calculated

### Infrastructure

**"Secure Score: Infrastructure" relies on Microsoft Defender for Cloud internal calculation and uses it as a data source.**

It calculates on a "Security control" level. The equation for determining the score for a security control is:

<img width="628" height="43" alt="image" src="https://github.com/user-attachments/assets/84a7c0de-a65f-441a-9f26-b3b1ee21deda" />

The current score for each control is a measure of the status of the resources within the control. Each individual security control contributes toward the secure score. Each resource that's affected by a recommendation within the control contributes toward the control's current score. The secure score doesn't include resources found in preview recommendations.

For example, the maximum score of 6 is divided by 78 because that's the sum of the healthy and unhealthy resources. So, 6 / 78 = 0.0769. Multiplying that by the number of healthy resources (4) results in the current score: 0.0769 * 4 = 0.31.

### Apps, Identity, Data, Devices
**These secure score values are getting from Microsoft Defender XDR product.**

Each recommendation is worth some points, and most are scored in a binary fashion. If you implement the recommended action, like create a new policy or turn on a specific setting, you get 100% of the points. For other recommended actions, points are given as a percentage of the total configuration. 

For example, a recommended action states you get 10 points by protecting all your users with multifactor authentication. You only have 50 of 100 total users protected, so you'd get a partial score of five points (50 protected / 100 total * 10 max pts = 5 pts).

### Total Secure Score  
Total "Secure Score" is an average value between Infrastructure Score and summarized score for Apps, Identity, Data, Devices 

Secure Score = (Infrastructure + Defender XDR Scores) / 2

## How to get it?
**Secure Score: Infrastructure** is included by default into Secure Score and will be calculated once "Security Features"  setting is enabled on a "Customer".
**Apps, Identity, Data, Devices** secure scores will be included into Secure Score after enabling "Defender XDR Integration" setting on a "Customer"

<img width="376" height="215" alt="image" src="https://github.com/user-attachments/assets/8b2da5b7-615f-40a1-9102-98b91629ee2e" />

For "Defender XDR Integration" setup instruction, see [MS Defender XDR integration](https://github.com/VIAcode/vBox/wiki/MS-Defender-XDR-integration)

## Where to see it ?
### Security Summary
There is a Secure Score widget on Security Summary page that displays current Secure Score value, last 30 days change and sub secure scores breakdown:
<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/f9c5cf80-342a-4e90-a777-52a711bd8f8e" />

### Security Recommendations
KPI Panel contains Secure Score current value with sub secure score breakdown
<img width="900" height="421" alt="image" src="https://github.com/user-attachments/assets/235aa54c-cc04-4a9a-8b8c-cb0b72bc16a5" />

It's possible to filter list of recommendations by selecting "Secure Score: X " scope where x one of the sub secure scores, to see only recommendations that affect the specific score.

Potential Score Increase columns shows how much it will impact the score once completed:

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/f80a9b80-af7a-46e1-89e7-60c4bcda48a9" />




