# Introduction 
This section is for defining the High level design for Voice and Text Over LoRa (VaTOL).

Voice and Text Over LoRa (VaTOL) shall be spitted into following basic Functional blocks.


***
*  **VaTOL Services**
      * VaTOL Manager
      * VaTOL Config

*  **Cryptography**
      * Crypto Manager
      * Crypto Engine
      * Crypto Config


*  **EDC Encoder [ Error Detection And Correction]**
      * EDC Manager
      * EDC Engine
      * EDC Config


*  **Networking**
      * Network Manager [Service Layer]
      * Network Protocol Manager [Transport Layer] 
      * Network TP [Transport Layer] 
      * Network Config

*  **Data Optimizer**
      * Text Data Optimizer [Text compression and de-compression]
      * Voice Data Optimizer [Voice compression and de-compression]
      * Raw Data Optimizer [Raw / binary Data compression and de-compression]
      * Optimizer Config

*  **Database**
      * User Profile Manager 
      * User History Manager 
      * Database Manager
      * Database Config

*  **Power Manager**
      * Life cycle Management
      * Battery manager
      * Power Config

*  **HW Abstraction**
      * Micro Abstraction Config
      * FEE HwAB [ Emulated flash layer abstraction] 
      * Network HwAb [Hardware Abstraction Layer] 
