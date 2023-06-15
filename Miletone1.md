# Architectural Drivers
## Functional Requirements

![image](https://github.com/BrunoYoo/SAT/assets/101427090/a07570d3-aeba-4be4-8e57-60ad25878f1f)

Function | Description
-- | --
User management | System shall provide to register/ store user account with Email and password
User management | System shall provide to update / change user account for Email and password
User management | System shall provide to add / update user information such as Name, First Name, Address
User management | System shall provide the ability for the administrator to view user accounts and disable, enable, and delete user accounts.

## Constraints

Type | Description
-- | --
Constraint | NOT allowed to use any Session Initiation Protocols (SIP) or any VoIP libraries in source code or library form
Constraint | Operating system should be Microsoft Windows 10 or 11.
Constraint | Developer tool should be Microsoft Visual Studio Community 2022 (64-bit) Version 17.5.5 or later

## QA 

N | Type | Description | QA Scenario (Stimulus / Source of stiulus / Artifact / Environment / Response / Response measure) | Priority
-- | -- | -- | -- | --
1 | Performance | System shall adjust video quality as necessary to maintain communication quality (latency) as possible | When network condition changed (Jitter / Network Bandwidth) for system operation, system will change video transmission quality within 1 second to keep communication latency to the defined threshold. | 3
2 | Performance | System shall support audio only call mode for poor network condition | When network condition changed (Jitter / Network Bandwidth) to the minimum threshold for the video transmission, system will detect the condition within 1 second and change to audio only mode. | 1
3 | Availability | System shall check unexpected call drop and notify user of proper information | When active call dropped by user or unexpected network conditions, System will detect this condition within 1 seconds and notify user proper message. | 2
4 | Security | System shall save user password in secure way not to expored by attackers who extract user data from server | When attackers extract user data from server in any cases, user password data should not be identified. | 4

## ASR (Key requirements)
- Items & Proper tactics & technical experiments. (Questions and result --> Answers)

N | Type | Description | Tactics
-- | -- | -- | --
1 | Performance | System shall adjust video quality as necessary to maintain communication quality (latency) as possible | Manage work requests
2 | Performance | System shall support audio only call mode for poor network condition | Manage work requests
3 | Availability | System shall check unexpected call drop and notify user of proper information | Monitor Tactics

# Design decisions 
- QA requirement, Design decision, Experiments plan

N | Type | Description | Design Decision | Experiments
-- | -- | -- | -- | --
1 | Performance | System shall adjust video quality as necessary to maintain communication quality (latency) as possible | Use dynamic video quality change logics by detecting realtime network conditions | Dynamic video quality experiments
2 | Performance | System shall support audio only call mode for poor network condition | Use dynamic video quality change logics by detecting realtime network conditions | Dynamic video quality experiments
3 | Availability | System shall check unexpected call drop and notify user of proper information | Use / Check Hearbeat signal to check condition of participant and determine call drop condition | Call drop experiments

## Experiment #1 : Dynamic video quality changes
## Experiment #2 : Call drop 

# Project Plan (Roadmap)



