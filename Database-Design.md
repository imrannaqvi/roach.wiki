**Role & Permissions**

A user have three levels of access and permissions, admin level (global level and top most level), organization level and project level. In the context of this project we will use database models as resources and actions on those tables as permissions so it is highly suitable to use ACL Models in our system.


0. resource and permission

   Resources and permissions are not stored in database rather registered by modules in system. All access levels have separate sets of roles and permissions.

1. role

   Table to store all the roles in system. Difference access levels have different roles.

   1. admin (global)
      1. admin
      2. user
      3. visitor
   2. organization
      1. owner
      2. admin
      3. product-manager
      4. project-manager
      5. developer
   3. project
      1. project-manager
      2. product-manager
      3. lead-developer
      3. developer
2. role_permission

   Table to store whether a role have allow/deny access to a permission.

3. user

   Table to store all the users in system. Role assigned to a user here acts as a admin/global role.

4. user_permission

   Table to store optional permissions with access allow/deny to that specific user. These permissions will overwrite any existing permissions in 'role_permission' table.

5. organization

   Table to store the organizations in the system.

6. organization_user

   This table will store the relation between organization and its users. Each entry will represent a user working in an organization with a specific organization level role.

7. organization_user_permission

   Table to store optional permissions with access allow/deny to that specific user under an organization. These permissions will overwrite any existing permissions in 'role_permission' table.

8. project_user

   This table will store the relation between project and its users. Each entry will represent a user working on a specific project with a project level role level role.

9. project_user_permission

   Table to store optional permissions with access allow/deny to that specific user working in a project. These permissions will overwrite any existing permissions in 'role_permission' table.

**Project & Tasks**

1. project

   Field 'parent_id' is used to self join for sub-projects, milestones, modules etc.

2. task

   Tasks itself. ( Different task types may have different workflows associated. )

3. comment

   Comments as conversations.

4. attachment

   Attachments.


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

3. workflow_action
   
   Action is performed to change task status from one to another. It is analogous to an edge or an arc but in this case it is one way.

**Legend:**

1. Field named 'uoc' in any table is user of creation of that record and a is foreign key to users tables primary key.

2. Field named 'uolu' in any table is user of last update of that record and a is foreign key to users tables primary key.

3. Field named 'toc' in any table is time of creation for that record. Default value for insertion is current date time.

4. Field named 'tolu' in any table is time of last update for that record. Default value for insertion is current date time and current date time on record update. 

5. Field named 'parent_id' in any table is used to self join with itself.