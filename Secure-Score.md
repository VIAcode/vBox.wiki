## What is "Secure Score" ?
Secure Score KPI is a measurement of organization's security posture within the Microsoft ecosystem. It provides a numerical score and actionable recommendations to help proactively improve your security defenses and reduce risk. A higher score indicates a stronger security posture and better protection against threats. 
Secure Score consist of following sub scores:
1. Infrastructure
1. Apps
1. Identity
1. Data
1. Devices

<img width="900" height="325" alt="image" src="https://github.com/user-attachments/assets/3dddef07-7a8d-4c83-82ac-f2bf946c4c9d" />

## How Secure Scores are calculated
Total "Secure Score" is an average value between 

### Infrastructure
Secure Score: Infrastructure relies on Microsoft Defender for Cloud internal calculation


### Apps, Identity, Data, Devices
Each recommendation is worth some points, and most are scored in a binary fashion. If you implement the recommended action, like create a new policy or turn on a specific setting, you get 100% of the points. For other recommended actions, points are given as a percentage of the total configuration.

For example, a recommended action states you get 10 points by protecting all your users with multifactor authentication. You only have 50 of 100 total users protected, so you'd get a partial score of five points (50 protected / 100 total * 10 max pts = 5 pts).