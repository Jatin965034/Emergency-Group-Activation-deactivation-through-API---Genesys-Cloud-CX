# Emergency-Group-Activation-deactivation-through-API---Genesys-Cloud-CX
This project demonstrates how to activate/deactivate an emergency group in Genesys Cloud CX using API and user input.
## 📌 Overview
This project demonstrates how to activate/deactivate an emergency group in Genesys Cloud CX using API and user input.

## ⚙️ Features
- User enters activation code via IVR
- Switch logic validates input
- API triggers emergency group activation/deactivation
- Dynamic routing based on status

## 🛠️ Tech Stack
- Genesys Cloud CX API
- Postman

## 🔄 Call Flow Logic
1. Collect input (activation code)
2. Validate using switch condition
3. Call API:
   - Activate Emergency Group
   - Deactivate Emergency Group
4. Route call accordingly

## 📡 API Used
PUT /api/v2/routing/emergencygroups/{groupId}
