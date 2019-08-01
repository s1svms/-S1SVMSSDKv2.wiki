[Method]
```css
public ManagementServer(string ipAddress, int portNumber, string userID, string userPassword, bool isPasswordHashed, int retryCount, SVMSClientType clientType, SVMSClientType_v2 clientType_v2 = SVMSClientType_v2.ExternalViewer, bool AutoLogin = true)
```

[Sample]
```css
ManagementServer managementServer = new ManagementServer("127.0.0.1", 8020, "root", "password", false, 1, SVMSClientType.externalclient);

#region Login
managementServer.ClientTypeCompleted += (managementServerKey, isSuccess, clientGUID, originalActionStructure) =>
{
    if (isSuccess == true)
    {
        Console.WriteLine(managementServerKey + " >>> " + "clientGUID: " + clientGUID);
    }
};

managementServer.LoginCompleted += (managementServerKey, isSuccess, isAdministrator, originalActionStructure) =>
{
    if (isSuccess == true)
    {
        Console.WriteLine(managementServerKey + " >>> " + "login completed.");
    }
    else
    {
        Console.WriteLine(managementServerKey + " >>> " + "login failed.");
    }
};
#region

```
