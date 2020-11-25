# Module viewpoint #
## Decomposition viewpoint ##
### Overview ###
[PDF version](https://github.com/patmach/DocSwArch/blob/main/img/ModuleDecomposition.pdf)

![Equipment usage viewpoint diagram](https://github.com/patmach/DocSwArch/blob/main/img/ModuleDecomposition.png)

### Presentation ###
Presentation submodule contains different views user would want to see when using this application: 
- **List of equipments** 
- **Equipment detail** 
- **List of reservations** on specified equipment 
- **Create reservations** 
  - user needs API for creating new reservation
- **List of examinations** on specified equipment 
- **Examination Detail** 
- **Authentication** 
  - user needs to authenticate himself to have access to the views above

### Domain ###
This module processes the requests from users, performs database updates and creates responses for users.

It is divided to **Services** and **Model** submodules: 
- **Model** is used as a structure for an easy access to data for **Services** 
- It has the following submodules: 
  - **Equipment** - represents the current state of equipment 
  - **Reservation** - list of reservations on the equipment 
  - **Examination** - list of examinations which were made on the equipment 
  - **User** - data for user authentication and authorization 
- **Services** processes user requests and updates **Model** accordingly 
- It consists of: 
  - **Authorization** **service** - it is used by every other service to authorize and authenticate the user who performs the request 
  - **Equipment** **services**: 
    - **Equipment** **API** - handles the connection to the **Presentation** 
    - **List** **equipments** 
    - **Get actual state** 
    - **Get detail** **information** 
  - **Reservation** **services**
    - **Reservation** **API** - handles the connection to the **Presentation** 
    - **Show** 
    - **Create** 
  - **Examination** **services**
    - **Examination** **API** - handles the connection to the **Presentation** 
    - **List examinations** 
    - **Get examination detail** 

### Data Providers ###
This module is divided into two submodules named **Data Access** and **Data Sources**:
  - **Data Access** submodule contains APIs that are used to communicate with Data Sources submodule, namely: 
      - Reservation gateway - allows to handle data about reservations 
      - Equipment gateway - allows to handle data about equipments 
      - Examination gateway - allows to handle data about examinations 
      - User gateway - is used to authenticate user 
- **Data Sources** submodule is used to persist data and consists of: 
  - Application Data – database that is used to store application data 
  - User, Roles - database that is used to store data about users and their roles 
  - Equipment API - allows to access data stored directly on the equipment 

## Usage viewpoint ##

For greater clarity, we split the usage viewpoint into three more detailed parts.

### Equipment ###

[PDF version](https://github.com/patmach/DocSwArch/blob/main/img/EquipmentUsageViewpoint.pdf)

![Equipment usage viewpoint diagram](https://github.com/patmach/DocSwArch/blob/main/img/EquipmentUsageViewpoint.png)

This part shows dependencies among modules used when the user wants to get data related to the equipment:
- UI module has following submodules:
  - List of equipments
  - Equipment detail
  - List of reservations
  - List of examinations  
  
  - Equipment detail submodule is-allowed-to-use following submodules:
    - List of reservations
    - List of examinations  
    
  - List of equipments and Equipment details submodules use:
    - Equipment Services module, concretely:
    - HTTP connector submodule, which after calls:
      - List equipments
      - Get actual state
      - Get detail information  
      
        Those submodules then use:
          - Model module, concretely:
          - Equipment submodule, which in turn uses:
            - Data Access module, concretely:
            - Equipment gateway submodule, which then use either:
              - Database with Application data
              - Equipment API  
        
      - Equipment Services module use:
        - Authorization service module, which then uses:
          - Model module, concretely:
          - User submodule, which in turn uses:
            - Data Access module, concretely:
            - User gateway submodule that uses:
              - Database with Users and Roles


### Reservation ###

[PDF version](https://github.com/patmach/DocSwArch/blob/main/img/ReservationUsageViewpoint.pdf)

![Reservaiton usage viewpoint diagram](https://github.com/patmach/DocSwArch/blob/main/img/ReservationUsageViewpoint.png)
              
This part shows dependencies among modules used when the user wants to get data related to the reservations:
- UI module has following submodules:
  - List of reservations
  - Create reservation  
  
  - List of reservations and Create reservation submodules use:
    - Reservation Services module, concretely:
    - HTTP connector submodule, which after calls:
      - Show
      - Create  
      
      - Those submodules then use:
        - Model module, concretely:
        - Reservation submodule, which in turn uses:
          - Data Access module, concretely:
          - Reservation gateway submodule, which then uses:
            - Database with Application data  
        
      - Create submodule uses (by reason of the reservations are created for specific users):
        - Model module, concretely:
        - User submodule, which in turn uses:
          - Data Access module, concretely:
          - User gateway submodule that then uses:
            - Database with Users and Roles  
        
      - Reservation Services module use:
        - Authorization service module, which then uses:
          - Model module, concretely:
          - User submodule that then uses:
            - Data Access module, concretely:
            - User gateway submodule that uses:
              - Database with Users and Roles


### Examination ###

[PDF version](https://github.com/patmach/DocSwArch/blob/main/img/ExaminationUsageViewpoint.pdf)

![Examination usage viewpoint diagram](https://github.com/patmach/DocSwArch/blob/main/img/ExaminationUsageViewpoint.png)

This part shows dependencies among modules used when the user wants to get data related to the examinations:
- UI module has following submodules:
  - List of examinations
  - Examinations detail  
  
  - List of examinations and Examinations detail submodules then use:
    - Examination Services module, concretely:
    - HTTP connector submodule, which after calls:
      - List examinations
      - Get examination detail  
      
      Those submodules then use:
        - Model module, concretely:
        - Examination submodule, which in turn uses:
          - Data Access module, concretely:
          - Examination gateway, which after either:  
            "uses":
              - Database with Application Data  
            or "is-allowed-to-use":
              - Examination gateway (in the case when data are not found in the database), which then uses: 
                - Equipment API  
          
      - Examination Services module use:
        - Authorization service module, which then uses:
          - Model module, concretely:
          - User submodule, which in turn uses:
            - Data Access module, concretely:
            - User gateway submodule that uses:
              - Database with Users and Roles

