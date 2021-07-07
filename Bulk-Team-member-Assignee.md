# Added Tables And column 
> these tables are temporary as these tables already exist 
## team_leader : 
* info of All team's leader
*  coloumn : [‘id’,'leader_id','leader_name','leader_email','status']. 
>1.  column['id'] : int(11), primary key , auto_increment
>2.  column['leader_id'] : varchar(255), Unique , not null
>3.  column['leader_name'] : varchar(255), not null
>4.  column['leader_email'] : varchar(255),
>5.  column['status'] : int(1), not null, default(1)   

## team_employee 
* info of All employees
*  coloumn : [‘id’,'mploy_id','mploy_name','mploy_email','status']. 
>1.  column['id'] : int(11), primary key , auto_increment
>2.  column['mploy_id'] : varchar(255), Unique , not null
>3.  column['mploy_name'] : varchar(255), not null
>4.  column['mploy_email'] : varchar(255),
>5.  column['status'] : int(1), not null, default(1)   

## team_employee_map
* stores the relation between employees their corresponding team's leader
*  coloumn : [‘id’,'leader_id','employ_id','status']. 
>1.  column['id'] : int(11), primary key , auto_increment
>2.  column['leader_id'] : varchar(255), Unique , not null
>3.  column['employ_id'] : varchar(255), not null
>4.  column['status'] : int(1), not null, default(1)   

***
#Table Used
* team_leader : fetch all the team leader
* team_employee : fetch all the employees
* team_employee_map : Map the employees with their team leader

***

# Models
### 	Leader
*  It contains the 'team_leader ' table .
* All fetching , updating, inserting, etc related to table 'team_leader ' is done using this models 
### 	Employee
 * It contains the ‘team_employee ’ table 
 *  All fetching , updating, inserting, etc related to table ‘team_employee ’ is done using this models.
### 	Mapping
 *  It contains the "team_employee_map" table .
*  All fetching , updating, inserting, etc related to table "team_employee_map" is done using this models.

***

# Controller  
> Name: Assigneec

***
# Assigneec's functions 
## 1. index() 
*  This function fetch all list of all team leader and their corresponding team-member from table 
### Variable used :- 
| Variable      | Type          | data |
| ------------- | ------------- |------- |
| $query  | Array  | List of all team leader and thier details |
| $data['client'] | Array  | List of all team leader , thier details and thier  with corresponding team member and thier details |

## 2.	upadate_laeder() 
*  This function Update  data related of table team_employee_map
### Variable used :- 
| Variable      | Type          | data |
| ------------- | ------------- |------- |
| $employee_map_id | Array  | list of all team employee id  |

***