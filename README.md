# Okta Identity Lifecycle Management (NBA Simulation)

This project simulates identity lifecycle management using NBA Western Conference teams to model a real-world IAM environment. The goal was to replicate how users are created, organized, and granted access based on identity attributes.

## User Provisioning and Identity Design

Connected to Okta using PowerShell and an SSWS API token to automate user creation.

Created users based on NBA players, assigning custom attributes such as Team, Position, and Contract Type to represent identity data in a structured environment.

## Group-Based Access Control

Created groups representing each Western Conference team.

Configured rules to automatically place users into the correct group based on the Team attribute, simulating dynamic group membership and identity lifecycle automation.

![Team groups](images/01-team-groups.png)

![Group rules, one per team](images/02-group-rules.png)

## Application Access Model

Created custom applications for each team, split into Frontcourt and Backcourt access.

Assigned users to applications based on their Position:

- Guards receive Backcourt access
- Forwards and Centers receive Frontcourt access

This model's role-based access control is combined with attribute driven decision making.

*Example: Jimmy Butler, a forward for the Warriors, gets the Warriors Frontcourt app.*

![Custom attributes on the user profile](images/03-custom-attributes.png)

![Warriors Frontcourt app assigned](images/04-frontcourt-app-access.png)
