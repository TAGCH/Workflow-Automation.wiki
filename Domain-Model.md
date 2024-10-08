## Iteration 1 Domain Model
![image](https://github.com/user-attachments/assets/baeca167-74f8-44a5-b88b-857f658f7885)

The model show relationships between these five classes as follows.

- User: create one or more workflows objects  
- Workflow: create a Trigger object  
- Trigger: choose the mode for implementing the action (such as set the timer to execute the action)  
- Action: execute the action according to trigger fixated datetime (Sending mails and updating excel files)  
- Task: record action logs and notify user  