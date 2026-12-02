# Azure Defender for Cloud Microsoft Sentinel Security Monitoring Lab


## Overview

This lab explored Microsoft Defender for Cloud, Microsoft Sentinel, Windows Security Events, and Network Watcher.

The goal was to understand how Azure collects security and network activity logs and how those logs can support security monitoring and threat detection.

## 1. Microsoft Sentinel – Setting Up Security Event Logs

To configure security event collection in Microsoft Sentinel:

      1. Open Microsoft Sentinel.

   <img width="497" height="282" alt="image" src="https://github.com/user-attachments/assets/996cb212-bcac-4b2a-bd48-68c6700f186f" />

     2. Navigate to **Content Management**.
     3. Select **Content Hub**.

   <img width="523" height="326" alt="image" src="https://github.com/user-attachments/assets/e1c7a028-1339-4376-a295-767b9a05446b" />

    4. Search for the Windows Security Events.

<img width="1005" height="375" alt="image" src="https://github.com/user-attachments/assets/3b367ad4-11bb-4fdb-9d34-599248bf3446" />


 It will ask if you wish to install and select yes. 

    5. Select the features needed and install the solution. Click manage at the bottom right of the screen. 


I selected Windows Security Events to explore how Windows activity can be collected and monitored for security purposes.

## 3. Configuring Defender Data Collection

     1. After installing the Windows Security Events solution, I explored its management settings.

     2. By selecting **Manage**, I could access the configuration options for Azure Monitor Agent (AMA) and automated data collection.

<img width="1853" height="727" alt="image" src="https://github.com/user-attachments/assets/745f158d-4c56-4c98-a3f1-c040e7810b0c" />

     3. Then select data collection 
 
 <img width="891" height="403" alt="image" src="https://github.com/user-attachments/assets/25ee01b5-2d40-4679-8169-9aa60e31b02f" />

    4.All events and then click save 

<img width="932" height="513" alt="image" src="https://github.com/user-attachments/assets/47f32bd1-b8d3-4fc8-8a2d-312192cd9fbc" />

    5. These settings help determine which Windows security events are collected and sent to the Log Analytics Workspace.

## 4. Configuring Sentinel Data Collection

    1. After completing Defender go to Windows Security Events via AMA. 

<img width="1382" height="627" alt="image" src="https://github.com/user-attachments/assets/b96b17dc-f6ef-454d-a83a-388190e8714b" />

    2. Then select create data collection rule. 


<img width="972" height="541" alt="image" src="https://github.com/user-attachments/assets/7a8b5dd3-ce4d-44c5-80e4-3f3bf8372e9c" />

    3. A pop up will appear on the right side of the screen as shown below. Create the rule name. 


<img width="592" height="277" alt="image" src="https://github.com/user-attachments/assets/480d8a70-0e0f-4d1d-9221-5e2919b59d36" />

    4. Then select the resource group at the bottom. Continue to create the rule. 

<img width="630" height="377" alt="image" src="https://github.com/user-attachments/assets/87bda86a-b0d4-44d4-849b-4e3539a577c4" />

    5. To verify the data collection is saved, return to the Windows Security Events via AMA page and select Refresh and it will appear as below. 

<img width="618" height="182" alt="image" src="https://github.com/user-attachments/assets/867b855f-16bf-4c8f-bca5-f574872e7dea" />

    6. To view the logs, go to Log Analytics workspace 

    7. Then click the workspace you would like to view. 

<img width="233" height="271" alt="image" src="https://github.com/user-attachments/assets/c11ac833-923a-4ef8-b0bd-89daecb4160d" />

    8. Then go to Logs 

<img width="477" height="480" alt="image" src="https://github.com/user-attachments/assets/0004ec45-4753-4bbb-b4a2-09995b1a9a35" />


    9. The query screen will appear with the logs if there are any. I don't have any present. 

<img width="982" height="507" alt="image" src="https://github.com/user-attachments/assets/f5710247-0d6e-4b93-85de-2ffb413e01c8" />




## 5. Verifying Virtual Machine Extensions


    1. Navigate to Virtual Machines in the Azure Portal.
  <img width="351" height="98" alt="image" src="https://github.com/user-attachments/assets/a997e26f-a4b1-4e2c-a95d-5857538233ef" />

    2. Select the virtual machine.
   <img width="441" height="337" alt="image" src="https://github.com/user-attachments/assets/df8e39ca-da5d-4a66-95f2-0893dceb9caf" />

    3. Select extensions and applications  
   <img width="477" height="551" alt="image" src="https://github.com/user-attachments/assets/c4e69cb8-73c2-4b2d-8132-953bd6bd09ff" />

    4. Review the installed extensions.

<img width="1373" height="322" alt="image" src="https://github.com/user-attachments/assets/2979bdf4-734e-4189-957a-f41b34c252b4" />


     5. The Azure Monitor Agent should appear if it was successfully installed and configured.

     6. The collected events can then be checked in the associated Log Analytics Workspace.

## 5. Microsoft Defender for Cloud – Cloud Security Settings

I explored the cloud security settings in Microsoft Defender for Cloud.

Adjusting these settings involved selecting the security features needed and saving the configuration.


<img width="1673" height="142" alt="image" src="https://github.com/user-attachments/assets/d78b2ecd-22b4-46ac-aa6a-d01925af8448" />

Defender for Cloud provides security recommendations and helps identify potential security risks across cloud resources.

## 6. Azure Network Watcher – Flow Logs

I also explored Network Watcher and its flow logging capabilities.

<img width="1171" height="317" alt="image" src="https://github.com/user-attachments/assets/267511e6-a557-4896-8cd2-f304159b787b" />

Select Flow logs 

<img width="241" height="391" alt="image" src="https://github.com/user-attachments/assets/68f9be32-01ff-4d72-8036-1da42bf9e643" />


Flow logs help capture information about network traffic moving through supported Azure network resources.

**Steps explored:**

1. Open Network Watcher.
2. Navigate to Flow Logs.
3. Select Create.
   <img width="676" height="707" alt="image" src="https://github.com/user-attachments/assets/9373bf49-5114-4ad2-9271-b33fbf37126f" />

4. Choose the appropriate network resource.
   <img width="1051" height="216" alt="image" src="https://github.com/user-attachments/assets/f3520360-ce88-428b-822b-52e78fdb9d5e" />

5. Select the required configuration fields.
6. Continue through the setup process.
7. Configure Traffic Analytics to process traffic information.
   <img width="636" height="341" alt="image" src="https://github.com/user-attachments/assets/b74ff722-3cbc-4ac8-a739-be794664c9b9" />

8. Select review and create. 

<img width="432" height="557" alt="image" src="https://github.com/user-attachments/assets/6ada6369-0615-4196-aaeb-d17723af000a" />


I explored setting the Traffic Analytics interval to 10 minutes, which can be adjusted depending on monitoring requirements.

## 7. What I Learned

This lab helped me understand how different Azure security services work together.

- **Microsoft Defender for Cloud:** Helps identify cloud security risks and provides security recommendations.
- **Microsoft Sentinel:** Collects and analyzes security events to identify potential threats.
- **Azure Monitor Agent (AMA):** Collects configured data from virtual machines.
- **Windows Security Events:** Provides visibility into Windows system and security activity.
- **Network Watcher:** Helps monitor and analyze network traffic.

## 8. Key Takeaway

I gained a better understanding of how security event collection and network monitoring support cloud security. I also learned how Azure Monitor Agent connects virtual machine activity to centralized logging, allowing security teams to investigate events and monitor potential threats.
