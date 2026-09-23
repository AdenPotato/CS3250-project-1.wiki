
```mermaid
flowchart LR
    %% Actor Definition
    Student["👤 Student"]

    %% System Boundary
    subgraph System ["GPA Tracker Application"]
        direction TB
        
        %% Use Cases
        UC_Register(["Register Account"])
        UC_Login(["Authenticate / Log In"])
        UC_ViewCourses(["View Completed Courses"])
        UC_AddCourse(["Add Completed Course"])
        UC_UpdateGrade(["Update Course Grade"])
        UC_DeleteCourse(["Delete Course"])
        UC_ViewGPA(["View Overall GPA"])
        UC_CalcGPA(["Calculate Overall GPA"])
    end

    %% Actor-to-Use-Case Associations
    Student --- UC_Register
    Student --- UC_Login
    Student --- UC_ViewCourses
    Student --- UC_AddCourse
    Student --- UC_UpdateGrade
    Student --- UC_DeleteCourse
    Student --- UC_ViewGPA

    %% Include Relationship
    UC_ViewGPA -. "<<include>>" .-> UC_CalcGPA
```