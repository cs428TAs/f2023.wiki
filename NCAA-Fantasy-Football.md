# NCAA Fantasy Football
## Description
The purpose of the NCAA Fantasy sports application is to provide users with a fantasy sports experience for college sports. Fantasy sports are the gamification of real world sports statistics. Users compete to create “fantasy” teams that play “games” based on the performance of players in the real world. This experience includes elements of creating a team, managing a team, viewing game results, and competing in a “league”. Our mobile app will also include the standard elements of user profiles, settings, and authentication. The ultimate goal of the app is to create the most enjoyable, engaging college fantasy sports experience possible. This will be measured by the number of active users and their engagement with the app. 


## Team Members
- Walter DeGering: System Architect
- Marcos Espino: Backend Engineer
- Taylor LeSueur: Product/Project Manager
- Andres Matos: Frontend Engineer
- Matthew Glaus: Full Stack Engineer

## Org Chart
![image](https://github.com/cs428TAs/f2023/assets/77336644/046c890f-dd2a-4c91-aeba-d1ed76b789b3)

## Status Reports
| # | Date | Link |
| ---- | ---- | ---- |
| 1   | 9/30  | https://docs.google.com/spreadsheets/d/1fpxzBNL3J5AEuy7MyxD5PjVpC36JXvpwF1KwVKezM-A/edit#gid=1049980227 |
| 2   | 10/7  | https://docs.google.com/spreadsheets/d/1FDNoPJ_YRydg5nDxlmfIGvQnJZSt_X9GmWKuZJhngsw/edit?usp=sharing |
| 3   | 10/14 | https://docs.google.com/spreadsheets/d/1X6t2WAVbNkVJJS53R0neubXbMy4hKHZcfMj9QwNb_AA/edit?usp=sharing |
| 4   | 10/21 | https://docs.google.com/spreadsheets/d/1BjjLRv8hfNQ71pPON8XKVv3NfPzQj2qmqh-c__HxcTA/edit?usp=sharing |
| 5   | 10/28 | https://docs.google.com/spreadsheets/d/16YZtfsePJRb1YC_c7TjdYu_w3urD8QH_sG7xcik5qV4/edit?usp=sharing |
| 6   | 11/4  | https://docs.google.com/spreadsheets/d/1qXDYO-q35rKWX3-F0zvOW_-jDyNh-xt3CcbgQ3-VxTU/edit?usp=sharing |
| 7   | 11/11 | https://docs.google.com/spreadsheets/d/1zGIYIoEGEnMotqJK3HquI7dx2AolKxwYR2fB2_3xEyE/edit?usp=sharing |
| 8   | 11/18 | https://docs.google.com/spreadsheets/d/1X-zbpguqU94SBNC13YQQsozieeK667LPAVH6OoVvang/edit?usp=sharing |
| 9   | 11/25 | https://docs.google.com/spreadsheets/d/1rmNIyCxsHxqXJRQyCvbLvitY4J9gjjUkQRhgofcgNlo/edit?usp=sharing |
| 10  | 12/09 | https://docs.google.com/spreadsheets/d/1o5Lxy8cNqxRkrpYnEz3VD7AfVAbJwm-2K4RD16-c4wI/edit?usp=sharing |



## Requirments

### Platform: Demo 1 
- Ability to create an account
- Login
- Logout

### League Creation: Demo 2
- The app should provide an option to create a new college fantasy football league.
- The user should be able to specify the league name.
- The user should be able to specify the draft date and number of teams.
- The user should be able to specify the number of teams.
- The app should generate a unique league ID for each created league.
- Once the league is created, the user should be able to invite friends to join using email addresses or a code.

### Snake Style Draft: Demo 3
- The app should support a snake-style draft.
- Users should be able to join the draft room at the specified draft date and time.
- The draft order can be randomized or set by the league manager before the draft begins.
- During the draft, users should have a timer for each pick (30-90 seconds), with the option to auto-draft if they don't pick in time.
- Drafted players should be added to each team's roster automatically.

### Beyond the Scope of this project
- Team Management
- Schedules
- Scoring Calculations
- Security
	- Password management
	- Forgot Password
	- Data encrypting
- External API
	- Ability to grab data from a source: for now we will 'mock' this in the project


## PERT and GERT Charts
### PERT
![PertChart drawio](https://github.com/cs428TAs/f2023/assets/71367210/a1078af0-6bc5-4962-bf23-33ccb0a11e26)

### GERT
This chart shows more of the granular Task details. This is to keep the PERT chart concise.
[https://docs.google.com/spreadsheets/d/11RzEaDDTW6ClxsbXxNh6aboYFj_-lK54a_ulM_ckTIw/edit?usp=sharing](https://docs.google.com/spreadsheets/d/11RzEaDDTW6ClxsbXxNh6aboYFj_-lK54a_ulM_ckTIw/edit?usp=sharing)

## Architecture and Design Document
This document contains our design chart, and well as relevant information on the cost, reliability, performance, scalability, and lifespan of our tech stack:
https://docs.google.com/document/d/1FTbxChFvgzl2hSmONHKNRsbh1YJfjFMQK42bUsVJI7o/edit?usp=sharing

## Test plan
[This document outlines the overall test plan for the application](https://docs.google.com/document/d/1qS4Pr2my6u85RyCUq0qKSGzNlG_NroPSO41EdG4TO_s/edit?usp=sharing)