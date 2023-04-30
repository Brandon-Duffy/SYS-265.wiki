> - DFS1 and 2 should be added to the Domain kitten.local at this point. 
  - Under 'Computer Management' on Server Manager; 
   - Go to the shares folder and create a share.
    - "UserProfHomeDir"
    - "UserProfile$"
    - "UserFolder$"

![image](https://user-images.githubusercontent.com/97912287/235368799-df5d3856-36f1-4dde-86c0-9474fc57acf1.png)
![image](https://user-images.githubusercontent.com/97912287/235368826-53942a4b-78c5-4e38-bb0c-0ec688678e80.png)

# Install File Services

- On both DFS1, DFS 2, and MGMT1, install DFS management tools from "Add Roles and Features"
- Create a Namespace and DFS Replication on MGMT1
- Add DFS Replication to DFS1 and DFS2
