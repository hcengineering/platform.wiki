# Use Case Scenario
1. Select target class for automation from dropdown (Card, Space, Board etc).
2. Select trigger.
3. Based on target class and its attributes supporting Automation render tabs (Move, Add, Remove, Dates, Fields, Custom Fields, Sort, Chunter, Tracker etc), each tab contains several commands which could be added to the trigger (Update/ Sort etc).
4. For attribute based commands, select attribute from drop down and configure command.
5. Add commands and Save automation

# Design
## Automation commands
![Screenshot from 2022-06-09 00-49-22](https://user-images.githubusercontent.com/8220420/172683866-1cfd85b8-0179-4708-9f44-e39b6cf95721.jpg)

## Automation object
- target class
- trigger
- fetch query
- list of Automation Commands to execute

## Commands
### Based on target class
![Screenshot from 2022-06-09 00-53-09](https://user-images.githubusercontent.com/8220420/172684395-1d53eb0d-d9ca-4c68-a24c-b3e69359925c.jpg)
### Based on attribute class
![Screenshot from 2022-06-09 00-54-50](https://user-images.githubusercontent.com/8220420/172684648-e3a38f4a-42f9-43bd-9a58-7c23ff2d4329.jpg)

## Triggers
### User action
- triggered from context menu (could choose several modes, e.g. context, editor etc, available modes could be configured by mixin, by default only context is available).
- calls Automation Service api by special action handler.
### Database trigger
- has one trigger catching database transactions
- finds all automation objects for transaction class (automation target class)
- checks what automations are applicable for object
- calls Automation Service api to execute commands

# Issues
One automation item can contain one trigger, but several actions to perform on it.

Move date field means updating it from current value, e.g. moving date value by 1 day would mean to update it to <current value + 1 date>.

Sorting  or Setting to the top / bottom of the list would required recalculating ranks on server.

Verify triggering is only once.
For example, rule is when the name contains some particular text, then a user updates the name again containing the same text, we should not trigger the action.

Values validation (??)
