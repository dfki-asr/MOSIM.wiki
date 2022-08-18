Each provided service must implement and extend the MMIServiceBase. In particular, the base service contains a setup and a generic consume method, as outlined below.

| **<interface>>  MMIServiceBase**|
| --- |
| +GetStatus(): map<string,string> <br> +GetDescription(): MServiceDescription <br> +Setup(avatar: MAvatarDescription, properties: map<string,string>): MBoolResponse <br> +Consume(properties: map<string,string>): map<string,string> <br> +Dispose(properties: map<string,string>): MBoolResponse <br> +Restart(properties: map<string,string>): MBoolResponse |

## Detailed description of available parameters:


| Function Name | Description |
| -- | -- |
| GetStatus | Returns the present status of the service. |
| GetDescription | Returns the specific MServiceDescription for the service. |
| Setup | Basic method to setup the service. This function can be used to reduce network traffic. For instance, <br> instead of transferring the full hierarchy, only the posture values can be transmitted if being initialized before. |
| Consume | Function to consume a service without needing the explicit interface. This can be utilized if new services <br> are added to the framework which signature is not known yet. |
| Dispose |  | 
| Restart |  | 