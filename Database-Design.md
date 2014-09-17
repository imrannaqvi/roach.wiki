**Role & Permissions**

1. roles
2. role_permissions
3. users
4. user_permissions
5. project_users
6. project_user_permissions
7. organizations
8. organization_users
9. organization_user_permissions


**Project & Tasks**

1. projects
2. tasks
3. comments
4. attachments

**Task Workflow**

Task workflow is the the life cycle of task adopted by any organization on per project basis.
There can be a global task workflow that can be used by any organization in any project.
Any organization can create their own private workflows specific to there requirements. 
Task workflow contains different status of task and actions that can be taken on any given task.

1. workflow
   
   Contains all the named workflows global and private to organization.
   Graph data structure is used to store workflows in database.  

2. workflow_status
   
   Contains all the possible status under a workflow, a status is analogous to a vertex or a nodes in graph data structures.

3. workflow_actions
   
   Action is performed to change task status from one to another. It is analogous to an edge or an arc but in this case it is one way.